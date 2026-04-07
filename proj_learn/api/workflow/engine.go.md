```go
for {
		if !role.IsMaster() { // standby
			time.Sleep(time.Second)
			continue
		}

		ctx := context.Background()

		w, err := e.wp.Get(ctx)
		if err != nil {
			log.Default().Infof("unknown error is found: %s", err)
			continue
		}

		var pipe wrapped.Pipeline

		e.mtx.Lock()
		for _, queue := range e.rsQueue {
			if len(queue) == 0 {
				continue
			}

			front := queue[0]

			// if front is already finished but not closed, remove it from queue
			if front.IsFinished(ctx) {
				logrus.Warningf("pipeline:%v is finished. type:%v, rid:%v, queueBy:%v, map:%v", front.ID(), front.Typ(), front.RID(), front.QueueBy(), front.ID())
				delete(e.rsMap, front.ID())

				if len(e.rsQueue[front.QueueBy()]) > 1 {
					e.rsQueue[front.QueueBy()] = e.rsQueue[front.QueueBy()][1:]
				} else {
					delete(e.rsQueue, front.QueueBy())
				}

				continue
			}

			if !front.Executable(ctx) || front.HasOwner() {
				logrus.Tracef("Blocked queue head. pipeline:%v, type:%v, rid:%v, queueBy:%v, map:%v\n", front.ID(), front.Typ(), front.RID(), front.QueueBy(), front.ID())
				logrus.Tracef("Blocked queue pipelines stat: %v\n", wrapped.Debug(queue))

				continue
			}

			pipe = queue[0]
			break
		}

		if pipe != nil {
			pipe.SetOwner(true)
		}
		e.mtx.Unlock()

		if pipe == nil { // Nothing to execute, sleep few second
			time.Sleep(time.Second)
			e.wp.Put(ctx, w)

			continue
		}

		w.Run(func() { // Execute task and push back to pool
			defer func(p wrapped.Pipeline) {
				p.SetOwner(false)
				isFinished := p.IsFinished(ctx)
				queue, ok := e.rsQueue[p.QueueBy()]
				if !ok {
					logrus.Debugf("pipeline:%v is not in queue, type:%v, rid:%v, queueBy:%v, map:%v", p.ID(), p.Typ(), p.RID(), p.QueueBy(), p.ID())
					e.wp.Put(ctx, w)

					return
				}
				isFront := queue[0] == p
				if isFinished && isFront {
					logrus.Debugf("pipeline:%v delete from queue, type:%v, rid:%v, queueBy:%v, map:%v", p.ID(), p.Typ(), p.RID(), p.QueueBy(), p.ID())
					e.mtx.Lock()
					delete(e.rsMap, p.ID())

					if len(e.rsQueue[p.QueueBy()]) > 1 {
						e.rsQueue[p.QueueBy()] = e.rsQueue[p.QueueBy()][1:]
					} else {
						delete(e.rsQueue, p.QueueBy())
					}
					e.mtx.Unlock()
				} else {
					logrus.Warningf("pipeline:%v is not finished, type:%v, rid:%v, queueBy:%v, map:%v", p.ID(), p.Typ(), p.RID(), p.QueueBy(), p.ID())
				}
				e.wp.Put(ctx, w)
			}(pipe)

			logrus.Infof("pipeline:%v start executing, type:%v, rid:%v, queueBy:%v, map:%v", pipe.ID(), pipe.Typ(), pipe.RID(), pipe.QueueBy(), pipe.ID())
			_ = pipe.Execute(ctx)
			logrus.Infof("pipeline:%v end executing, type:%v, rid:%v, queueBy:%v, map:%v", pipe.ID(), pipe.Typ(), pipe.RID(), pipe.QueueBy(), pipe.ID())
		})
	}
```

