# Data Schema

## Directory layout
```text
workspace/
  projects/
    multifamily/
      los-angeles/
        5227-eagle-dale-ave/
          _meta.yaml
          materials/
          notes/
          reviews/
          underwrite/
          maps/
          comps/
          diligence/
```

## `_meta.yaml` top-level structure
- `project`: immutable project identity and physical asset facts
- `classification`: hold / adu / hybrid and current workflow lane
- `source_data`: listing, rent roll, operating, zoning, neighborhood inputs
- `assumptions`: acquisition, construction, financing, income, exit assumptions
- `outputs`: underwrite and finance outputs
- `reviews`: file pointers and ratings by role
- `workflow`: status history, next action, blockers
- `audit`: timestamps and human/agent provenance

## Philosophy
`_meta.yaml` is not just a status file. It is the project-level index for:
- known facts
- assumption versions
- derived outputs
- review progression
- missing information
