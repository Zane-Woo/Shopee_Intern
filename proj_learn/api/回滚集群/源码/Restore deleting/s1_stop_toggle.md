```go
package restoredeletecluster

import (
	"context"

	"git.garena.com/shopee/platform/cache/control-plane/api/cluster/service/generalcluster"
	"git.garena.com/shopee/platform/cache/control-plane/api/config"
	"git.garena.com/shopee/platform/cache/control-plane/api/dao"
	"git.garena.com/shopee/platform/cache/control-plane/api/dao/tickethelper"
	"git.garena.com/shopee/platform/cache/control-plane/api/third_party/kube"
	"git.garena.com/shopee/platform/cache/control-plane/api/workflow/model/pipeline"
	"git.garena.com/shopee/platform/cache/control-plane/api/workflow/model/step"
	"git.garena.com/shopee/platform/cache/control-plane/pkg/errors"
	"git.garena.com/shopee/platform/cache/control-plane/pkg/log"
	"git.garena.com/shopee/platform/cache/control-plane/protocol/gen/cache/v1/api"
)

// step 1
type StepStopToggle struct {
	conf          *config.Config
	dao           dao.DAO
	kubeClientHub kube.ClientHub
	ticketHelper  *tickethelper.TicketHelper
}

func (s *StepStopToggle) Name() string {
	return "RestoreDeletingCluster:StopToggle"
}

func (s *StepStopToggle) Clone() step.Step {
	return &StepStopToggle{
		conf:          s.conf,
		dao:           s.dao,
		kubeClientHub: s.kubeClientHub,
		ticketHelper:  s.ticketHelper,
	}
}

func (s *StepStopToggle) AsyncExec(ctx context.Context) error {
	// 获取cluster
	logger := log.Extract(ctx)
	pp, ok := pipeline.ExtractPayload(ctx)
	if !ok {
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
		return err
	}

	ins, err := generalcluster.NewInstance(ctx, s.kubeClientHub, c)
	if err != nil {
		return err
	}

	if c.ClusterType == api.Cluster_TYPE_HAELASTIC || c.ClusterType == api.Cluster_TYPE_ELASTIC {
		err = ins.ProxyToggle(ctx, false)
		if err != nil {
			return err
		}
	}

	return nil
}

func (s *StepStopToggle) ExecResult(ctx context.Context) (bool, error) {
	return true, nil
}

func NewStepStopToggle(
	conf *config.Config,
	dao dao.DAO,
	clientHub kube.ClientHub,
	ticketHelper *tickethelper.TicketHelper,
) *StepStopToggle {
	s := &StepStopToggle{
		dao:           dao,
		conf:          conf,
		kubeClientHub: clientHub,
		ticketHelper:  ticketHelper,
	}

	return s
}

```

