```go
package restoredeletecluster

import (
	"context"
	"git.garena.com/shopee/platform/cache/control-plane/api/config"
	"git.garena.com/shopee/platform/cache/control-plane/api/dao"
	"git.garena.com/shopee/platform/cache/control-plane/api/dao/tickethelper"
	"git.garena.com/shopee/platform/cache/control-plane/api/workflow/model/pipeline"
	"git.garena.com/shopee/platform/cache/control-plane/api/workflow/model/step"
	"git.garena.com/shopee/platform/cache/control-plane/pkg/errors"
	"git.garena.com/shopee/platform/cache/control-plane/pkg/log"
)

type StepCloseTicket struct {
	conf         *config.Config
	dao          dao.DAO
	ticketHelper *tickethelper.TicketHelper
}

func (s *StepCloseTicket) Name() string {
	return "RestoreDeletingCluster:CloseTicket"
}

func (s *StepCloseTicket) Clone() step.Step {
	return &StepCloseTicket{
		conf:         s.conf,
		dao:          s.dao,
		ticketHelper: s.ticketHelper,
	}
}

func (s *StepCloseTicket) AsyncExec(ctx context.Context) (err error) {
	logger := log.Extract(ctx)

	pp, ok := pipeline.ExtractPayload(ctx)
	if !ok {
		return errors.Internal("not found payload in context").Err()
	}

	ticket, err := s.dao.Ticket().Get(ctx, pp.TicketID)
	if err != nil {
		return err
	}
	if ticket.GetExtra().GetDisableSwp() {
		return nil
	}
	err = s.ticketHelper.TransformToSuccess(ctx, ticket)
	if err != nil {
		logger.WithError(err).Error("failed to transform to success")
		return err
	}
	return nil
}

func (s *StepCloseTicket) ExecResult(ctx context.Context) (ok bool, err error) {
	return true, nil
}

func NewStepCloseTicket(conf *config.Config, dao dao.DAO, ticketHelper *tickethelper.TicketHelper) *StepCloseTicket {
	s := &StepCloseTicket{
		conf:         conf,
		dao:          dao,
		ticketHelper: ticketHelper,
	}
	return s
}

```

