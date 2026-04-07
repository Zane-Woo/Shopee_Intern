```go
func (s *Service) SubmitRestoreDeletingClusterTicket(ctx context.Context, t *cluster.Ticket) (*cluster.Ticket, error) {
	logger := log.Extract(ctx)

	p := t.GetPayload().GetRestoreDeletingCluster()
	ClusterID := p.GetClusterId()
	// get the cluster,and check if it's satisfy the deleting condition.
	if p.GetClusterId() == 0 {
		return nil, errors.Internal("cluster id is 0").Err()
	}
	deletingCluster, err := s.dao.Cluster().Get(ctx, ClusterID)
	if err != nil {
		logger.WithError(err).Error("failed to get deleting cluster")
		return nil, err
	}
	if !deletingCluster.IsDeleting() {
		logger.WithError(err).Error("the cluster status is not DELETING, can not execute restoring deleting cluster")
		return nil, fmt.Errorf("the cluster status is not DELETING, can not execute restore: %v", err)
	}
	err = s.dao.TX(func(d dao.DAO) error {
		err = s.createSWPTicket(ctx, d, t)
		if err != nil {
			return err
		}

		defer func() {
			if err == nil {
				return
			}
			// Process rollback flow: delete swp ticket, return budget quota if has any err
			err1 := s.deleteSWPTicket(ctx, t)
			if err1 != nil {
				logger.WithError(err1).WithField("ticketID", t.GetThirdTicketID()).Errorf("failed to delete ticket")
			}
		}()

		err = d.Ticket().Update(ctx, t)
		if err != nil {
			logger.Errorf("failed to update ticket. err:%v", err)
			return fmt.Errorf("failed to update ticket: %w", err)
		}
		return nil
	})
	if err != nil {
		return nil, err
	}

	return t, nil
}

```



```go
func (s *Service) CreateReleaseRestoreDeletingCluster(ctx context.Context, t *cluster.Ticket) error {
	p := t.GetPayload().GetRestoreDeletingCluster()

	c, err := s.dao.Cluster().Get(ctx, p.GetClusterId())
	if err != nil {
		return err
	}
	toggleStop := restoredeletecluster.NewStepStopToggle(s.conf, s.dao, s.kubeCliHub, s.ticketHelper)
	restoreDeleting := restoredeletecluster.NewStepRestoreDeletingCluster(s.conf, s.dao, s.kubeCliHub, s.ticketHelper)
	closeTicket := restoredeletecluster.NewStepCloseTicket(s.conf, s.dao, s.ticketHelper)
	// add steps
	rc := cluster.NewReleaseCluster(c, 100)
	rid, err := s.pipeService.CreateClusterGrayscalePipe(ctx, &args.ClusterGrayscalePipe{
		TicketID:     t.GetId(),
		Cluster:      cluster.NewReleaseCluster(c, 100),
		Steps:        []step.Step{toggleStop, restoreDeleting, closeTicket},
		InstanceType: pkgConstants.WorkflowInstanceTypeResourceP2,
	})

	if err != nil {
		return fmt.Errorf("failed to create pipeline 'Restore Deleting Cluster': %w", err)
	}

	_, err = s.pipeService.CreateClusterGrayscale(ctx, &args.ClusterGrayscale{
		TicketID:  t.GetId(),
		ReleaseID: rid,
		Cluster:   rc,
		ScaleType: api.ReleaseScaleType_Scaling,
	})
	if err != nil {
		return fmt.Errorf("failed to create cluster grayscale 'CreateCluster': %w", err)
	}

	t.ReleaseId = rid
	t.ClusterId = c.GetId()

	err = s.dao.Ticket().Update(ctx, t)
	if err != nil {
		return err
	}

	return nil
}

```

