# Protocol Quotas and Governance Limits (#751)

- **`MAX_OPEN_PROPOSALS_PER_MEMBER = 3`**: Each active member may have at most
  3 simultaneously open proposals (across loan and treasury proposals) before
  new submissions are rejected with `Error::TooManyOpenProposals`.
- **`TIMELOCK_DURATION = 48 hours (172,800s)`**: Delay between proposing and
  executing a policy update.
- **`NAME_MIN_LEN = 3` / `NAME_MAX_LEN = 32`**: Valid length bounds for
  registered member names.
