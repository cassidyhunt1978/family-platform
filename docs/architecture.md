# Architecture Notes

## Status

Early-stage planning.

## Initial Assumptions

- The platform should be family-centric and relationship-aware.
- It should support community, groups, ventures, faith, and related social structures.
- Operationally, it should be deployable into Proxmox-managed Linux containers.
- Initial development can optimize for clarity and speed over premature microservice complexity.

## Working Direction

Start with a single coherent application boundary unless there is a strong reason to split services early.

## To Define

- core domain model
- auth and identity model
- data model
- API strategy
- frontend strategy
- moderation/admin model
- messaging/notification model
