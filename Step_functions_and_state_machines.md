---
tags:
  - AWS
created: 2026-03-20T18:30
updated: 2026-08-07T10:09
---


> _AWS Step Functions_ is an AWS service that allows you to coordinate distributed applications and microservices by creating workflows.

Workflows comprise a series of steps, known as **state machines**.
A state machine defines:

- the states of the workflow
- the transitions between states
- the inputs and outputs of each state

State machines are defined via a JSON object which specifies the states and the
transitions between them. It also includes error catchers and retry logic.

At the beginning you define a `StartAt` state which is the entrypoint of the
state machine. This can be manually triggered, or more likely, triggered by
another AWS service such as a [Lambda](Lambda_programming_model.md), an
[API Gateway](API_Gateway.md) request or a messaging/queue event.

The state machine ultimately ends at an end state. In between are various
intermediary states which can include:

- Task states  
	- Perform work in the state machine
- Choice states
	- Choose between different paths in the workflow
- Fail/succeed states
	- Stop the workflow with a failure or success
- Pass states
	- Pass output or some fixed data to another state
- Wait states
	- Pause the workflow for a specified amount of time
- Parallel state
	- Begin parallel branches of execution
- Map state
	- Repeat execution for each item of input



## 

The diagram below shows the definition of a given state machine. On the left is
the JSON specification. On the right is a diagramatic representation that shows
the control flow and all possible steps that comprise a given pathway / state:

![](img/state-machine-definition.png)

For each execution of the state machine (each time it is triggered) you can
review the runtime. The flow diagram will highlight green to show the given
pathway, and you can also see the inputs and outputs for each step and any
errors:

![](img/state-machine-execution.png)
