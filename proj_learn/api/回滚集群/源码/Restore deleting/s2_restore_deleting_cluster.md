```go
package restoredeletecluster

import (
	"context"
	"fmt"
	"git.garena.com/shopee/platform/cache/control-plane/api/cluster"
	"git.garena.com/shopee/platform/cache/control-plane/api/cluster/service/generalcluster"
	"git.garena.com/shopee/platform/cache/control-plane/api/config"
	"git.garena.com/shopee/platform/cache/control-plane/api/dao"
	"git.garena.com/shopee/platform/cache/control-plane/api/dao/tickethelper"
	"git.garena.com/shopee/platform/cache/control-plane/api/third_party/kube"
	"git.garena.com/shopee/platform/cache/control-plane/api/workflow/model/pipeline"
	"git.garena.com/shopee/platform/cache/control-plane/api/workflow/model/step"
	"git.garena.com/shopee/platform/cache/control-plane/pkg/errors"
	"git.garena.com/shopee/platform/cache/control-plane/pkg/log"
)

type StepRestoreDeletingCluster struct {
	conf          *config.Config
	dao           dao.DAO
	kubeClientHub kube.ClientHub
	ticketHelper  *tickethelper.TicketHelper
}

func (s *StepRestoreDeletingCluster) Name() string {
	return "RestoreDeletingCluster:RestoreDeletingCluster"
}

func (s *StepRestoreDeletingCluster) Clone() step.Step {
	return &StepRestoreDeletingCluster{
		conf:          s.conf,
		dao:           s.dao,
		kubeClientHub: s.kubeClientHub,
		ticketHelper:  s.ticketHelper,
	}
}

func (s *StepRestoreDeletingCluster) restoreCluster(ctx context.Context, c *cluster.Cluster) error {
	updateCluster := c.UnMarkDeleting()
	err := s.dao.Cluster().Save(ctx, updateCluster)
	if err != nil {
		return err
	}
	return nil
}

func (s *StepRestoreDeletingCluster) AsyncExec(ctx context.Context) error {
	var err error
	logger := log.Extract(ctx)
	pp, ok := pipeline.ExtractPayload(ctx)
	if !ok {
		logger.Error("failed to extract payload")
		return errors.Internal("not found payload in context").Err()
	}
	t, err := s.dao.Ticket().Get(ctx, pp.TicketID)
	if err != nil {
		return err
	}
	defer func() {
		if err == nil || t.GetExtra().GetDisableSwp() {
			return
		}
		thErr := s.ticketHelper.TransformToFailed(ctx, t, err)
		if thErr != nil {
			logger.WithError(thErr).Error("failed to transform ticket to failed")
		}
	}()

	request := t.GetPayload().GetRestoreDeletingCluster()
	c, err := s.dao.Cluster().Get(ctx, request.ClusterId)
	if err != nil {
		logger.WithError(err).Error("failed to get cluster")
		return err
	}
	if !c.IsDeleting() {
		logger.WithError(err).Error("cluster is not deleting")
		return fmt.Errorf("cluster %v is not deleting", request.ClusterId)
	}

	ins, err := generalcluster.NewInstance(ctx, s.kubeClientHub, c)
	if err != nil {
		logger.WithError(err).Error("failed to create instance")
	}
	err = ins.PatchClusterDeletionTimeTampToEmpty(ctx)
	if err != nil {
		logger.WithError(err).Error("failed to patch cluster deletion time")
	}

	return nil
}

func (s *StepRestoreDeletingCluster) ExecResult(ctx context.Context) (bool, error) {
	logger := log.Extract(ctx)
	pp, ok := pipeline.ExtractPayload(ctx)
	if !ok {
		return false, errors.Internal("not found payload in context").Err()
	}
	t, err := s.dao.Ticket().Get(ctx, pp.TicketID)
	if err != nil {
		return false, err
	}
	request := t.GetPayload().GetRestoreDeletingCluster()
	c, err := s.dao.Cluster().Get(ctx, request.ClusterId)
	if err != nil {
		return false, err
	}
	ins, err := generalcluster.NewInstance(ctx, s.kubeClientHub, c)
	if err != nil {
		return false, err
	}

	if !ins.IsRunning(ctx) {
		return false, err
	}
	err = ins.Pause(ctx)
	if err != nil {
		return false, err
	}
	err = s.restoreCluster(ctx, c)
	if err != nil {
		logger.WithError(err).Error("failed to restore cluster")
		return false, err
	}

	return true, nil
}

func NewStepRestoreDeletingCluster(
	conf *config.Config,
	dao dao.DAO,

	clientHub kube.ClientHub,
	ticketHelper *tickethelper.TicketHelper,
) *StepRestoreDeletingCluster {
	s := &StepRestoreDeletingCluster{
		dao:           dao,
		conf:          conf,
		kubeClientHub: clientHub,
		ticketHelper:  ticketHelper,
	}

	return s
}

```



清除时间戳的源码

```go
func (e *Elastic) PatchClusterDeletionTimeTampToEmpty(ctx context.Context) error {
	cp := e.obj.DeepCopy()

	if _, exist := cp.ObjectMeta.Annotations[constants.AnnotationClusterDeletionTimestamp]; !exist {
		return nil
	}
	delete(cp.ObjectMeta.Annotations, constants.AnnotationClusterDeletionTimestamp)

	cp.Spec.Paused = false
	err := e.patch(ctx, cp)
	if err != nil {
		return errors.Internal("failed to patch cluster deletion timestamp. err:%v", err).Err()
	}
	return nil
}

func (e *Elastic) patch(ctx context.Context, cp *apisv1.Cluster) error {
	patch, err := jsondiff.Compare(e.obj, cp)
	if err != nil {
		return errors.Internal("failed to compare cluster object. err:%v", err).Err()
	}

	patchData, err := json.Marshal(patch)
	if err != nil {
		return errors.Internal("failed to marshal patch data").Err()
	}

	_, err = e.cli.CC().ApisV1().Clusters(e.obj.GetNamespace()).Patch(ctx, e.obj.GetName(), types.JSONPatchType, patchData, metav1.PatchOptions{})
	if err != nil {
		return errors.Internal("failed to patch proxy deployment mode annotation. namespace:%v cluster:%v err:%v", e.obj.GetNamespace(), e.obj.GetName(), err).Err()
	}
	return nil
}
```

