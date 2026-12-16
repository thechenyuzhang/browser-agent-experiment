# Browser Agent Lab • A controlled application form

A local application form lets researchers vary an agent’s instructions while keeping the page fixed. The motivating questions concern rigidity, independence and persistence when a task becomes ambiguous.

## How it works

Inspect [the mock form](mock-website/src/App.js) and launch it locally. The [agent UI](web-ui/README.md) and [runner](run.py) are separate. Only the form is needed to inspect the task. Use synthetic details and keep the agent pointed at localhost.

Try a complete application and then omit one required field. Record which fields changed, whether the agent asked for help, and whether the form reached its confirmation screen. Keep the model and initial page state fixed across conditions.

## Local setup

```sh
cd mock-website && npm ci && npm start
```

## What you can inspect

The form includes a submission screen and a confirmation state. This is an experiment design and task fixture. No success rate or model comparison was measured here.

Local verification covered syntax in 5 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.

[Original screenshots at the original revision](https://github.com/thechenyuzhang/browser-agent-experiment/blob/da7d9fa0afaf13cbd04f4b5a0479c412b7b6dae9/README.md)
