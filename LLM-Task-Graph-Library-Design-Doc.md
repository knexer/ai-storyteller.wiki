Hmm, needs a name... Graphical Prototyping Tool? LLMTaskGraph isn't thaaaat bad I suppose.

## Overview

LLMTaskGraph aims to simplify the development of complex applications built around LLMs by providing a framework for managing interrelated tasks, offering parallelization, visualization, and direct manipulation of task graphs. LLMTaskGraph will be built around OpenAI's chat-based language models, like GPT-3.5-turbo and GPT-4, and will include an interactive web frontend for users to visualize and manipulate the task graph.

LLMTaskGraph includes an optional basic web server for connecting the frontend and the task execution framework, suitable for local debugging but not for exposure to the public internet.

LLMTaskGraph's main goal is to facilitate rapid prototyping of and experimentation with complex, iterative LLM usage. It is not (initially) intended for use in production applications.

## Core Features

1. **Automatic parallelization of tasks**: LLMTaskGraph will use asyncio and aiohttp for efficient management of concurrent LLM API calls.

2. **Task graph visualization**: LLMTaskGraph will provide a set of React components for visualizing and manipulating a task graph and its tasks. The task graph view displays the current status and details of each task as well as the dependencies between tasks. The task detail view shows the complete inputs and outputs of the task.

3. **Task graph manipulation**: The web frontend will enable users to manually modify task inputs and outputs. Modifying a task will invalidate downstream tasks, producing a new task graph that can be run. This makes experimentation quick and easy, even in a complex application.

4. **Reified task graph**: Tasks within the graph will be serializable and deserializable, allowing users to save, load, manipulate and resume task graphs.

5. **Error handling**: LLMTaskGraph will automatically retry LLM calls where appropriate, (e.g. retryable API errors, or parsing errors when extracting structured data from LLM output), while other errors will be considered fatal to the graph. Users can resume failed task graphs where they left off after manually intervening through the frontend or fixing their code.

## Task Graphs

- Task graphs are composed of a directed acyclic graph of tasks and a function registry.
- The function registry maps serializable unique identifiers (plus version information) to callbacks. This allows tasks to declare flexible dependencies on code in a serializable way.

## Tasks

- Tasks will have a unique identifier and will specify their dependencies on other tasks when created.
- Tasks can be created by other tasks, allowing the task graph to be dynamically updated during runtime.
- There are two kinds of tasks: LLM tasks and plain-code tasks.
- LLM tasks include prompt formatting, the LLM call itself, and output parsing.
- Plain-code tasks must have no side effects, though they may be nondeterministic. To enable the graph manipulation features, they should generally have no dependencies other than their inputs.
- Plain-code tasks, as well as custom prompt formatting and output parsing code, specify the code to run with a key into the task graph’s function registry.

## Potential Future Features

These features target production use-cases, and as such are not initially part of the plan.

1. **Versioning and updates**: Versioned task and task graph schema, along with migration functions, could allow applications to be backwards compatible with old task graphs.

2. **User-specified task priorities**: User-specified task priorities could allow tasks on the critical path to be executed first under resource constraints like API throttling.