# Opening design breakdowns

Send the JSON to the user before critique or production. The [schema](../schemas/design-breakdown.schema.json) describes the format and needs no runtime dependency. Use empty arrays where appropriate. Each example below is the first design output for its own fictional brief.

## Critique from two images

```json
{
  "mode": "CRITIQUE",
  "request": "Compare the draft with the reference for readability.",
  "deliverable": "A critique.",
  "inputs": [
    {
      "source": "Draft",
      "kind": "artwork",
      "evidence": [
        "The headline overlaps the portrait."
      ]
    },
    {
      "source": "Reference",
      "kind": "image",
      "evidence": [
        "The headline sits in a clear margin."
      ]
    }
  ],
  "constraints": [
    "Preserve the headline."
  ],
  "interpretations": [
    "The reference creates a distinct reading area."
  ],
  "proposed_direction": [
    "Assess the headline at feed size."
  ],
  "unknowns": [
    "Final display size is unspecified."
  ]
}
```

## Original work from a written idea

```json
{
  "mode": "CREATE",
  "request": "Make a window poster for a book exchange.",
  "deliverable": "A portrait poster.",
  "inputs": [
    {
      "source": "User brief",
      "kind": "written idea",
      "evidence": [
        "Neighbors bring one book and take one."
      ]
    }
  ],
  "constraints": [
    "Exact headline: Bring one. Take one."
  ],
  "interpretations": [],
  "proposed_direction": [
    "Use a handoff between two readers to show how the exchange works."
  ],
  "unknowns": []
}
```

## Revision from feedback

```json
{
  "mode": "ADAPT",
  "request": "Enlarge the title.",
  "deliverable": "An updated poster.",
  "inputs": [
    {
      "source": "Approved poster",
      "kind": "prior artwork",
      "evidence": [
        "The title sits above the handoff."
      ]
    },
    {
      "source": "Feedback",
      "kind": "revision",
      "evidence": [
        "Increase the title size."
      ]
    }
  ],
  "constraints": [
    "Keep the approved wording and illustration."
  ],
  "interpretations": [],
  "proposed_direction": [
    "Scale the title within the existing top margin."
  ],
  "unknowns": []
}
```
