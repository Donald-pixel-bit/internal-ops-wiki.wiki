# Production Deployment Checklist

## Pre-Deployment Gates
- [x] Confirm all pull request review approvals are merged into `main`.
- [x] Verify staging smoke tests pass with zero error spikes.
- [x] Announce the deployment window in the operations channel 15 minutes prior

## Post-Deployment Verification
- Monitor HTTP 5xx error rates latency dashboards for 10 minutes following rollout.

