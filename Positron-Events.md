
The Positron client communicates with language runtimes through the use of so-called **language runtime events**. Because these event definitions and interfaces need to be generated and synchronized across different programming languages, we:

1. Maintain a single "source of truth" for the definitions of all client events used in the Positron code base, at [positron/events.yaml](https://github.com/rstudio/positron/blob/main/positron/events.yaml);

2. Make it as easy as possible to add, or change, existing event definitions, by auto-generating the event definitions and interfaces with [positron/scripts/generate-events.ts](https://github.com/rstudio/positron/blob/main/positron/scripts/generate-events.ts).


## Adding a Language Runtime Event

To add a new language runtime event, it should suffice to:

- Add the new event definition in [positron/events.yaml](https://github.com/rstudio/positron/blob/main/positron/events.yaml);
- From the repository root, run `npx ts-node positron/scripts/generate-events.ts`.

After running this, you should see the relevant event definitions updated.