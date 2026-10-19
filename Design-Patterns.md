# Design Patterns

Diagram sources are committed in `/docs`: `gof-template-method.mmd`, `gof-factory-method.mmd`, `gof-adapter.mmd`.

## Part 1: GoF Patterns Found in Langflow

### 1a. Template Method: `LCModelComponent` (source: [`gof-template-method.mmd`](https://github.com/ava33333/langflow/blob/a8-design-patterns/docs/gof-template-method.mmd))

| Role | Class | File |
|---|---|---|
| Abstract class | `LCModelComponent` | `src/lfx/src/lfx/base/models/model.py` |
| Template method | `text_response()` | `model.py:119` |
| Primitive (abstract) step | `build_model()` | `model.py:426` |
| Concrete class | `AnthropicModelComponent` | `src/bundles/anthropic/src/lfx_anthropic/components/anthropic/anthropic.py:20` |
| Concrete class | `AzureChatOpenAIComponent` | `src/bundles/azure/src/lfx_azure/components/azure/azure_openai.py:11` |

```mermaid
classDiagram
    class Component
    class LCModelComponent {
        <<abstract>>
        +stream: bool
        +input_value: str
        +system_message: str
        +text_response() Message
        +get_chat_result(runnable, stream, input_value, system_message) Message
        +build_model() LanguageModel*
    }
    class AnthropicModelComponent {
        +build_model() LanguageModel
    }
    class AzureChatOpenAIComponent {
        +build_model() LanguageModel
    }
    Component <|-- LCModelComponent
    LCModelComponent <|-- AnthropicModelComponent
    LCModelComponent <|-- AzureChatOpenAIComponent
    note for LCModelComponent "text_response() calls build_model(),
which each provider overrides"
```

```python
# src/lfx/src/lfx/base/models/model.py
async def text_response(self) -> Message:
    output = self.build_model()
    result = await self.get_chat_result(
        runnable=output, stream=self.stream, input_value=self.input_value, system_message=self.system_message
    )
    self.status = result
    return result

@abstractmethod
def build_model(self) -> LanguageModel:
```

**Problem it solves here:** Langflow has a lot of LLM provider bundles (Anthropic, Azure OpenAI, Amazon Bedrock, IBM watsonx, and more), and every one of them has to run a prompt the same way. `LCModelComponent.text_response()` runs those steps in order (building the model, sending the input and system message, handling streaming, setting the status) and calls the child class for the one step that differs, `build_model()`. Each provider only fills in that one step. Without this, every provider would have its own copy of the shared steps, which makes maintenance much harder: a fix or new feature in streaming would have to be made in every copy, and any copy that got missed would make that provider behave differently from the rest.

### 1b. Factory Method: `ServiceFactory` / `ServiceManager` (source: [`gof-factory-method.mmd`](https://github.com/ava33333/langflow/blob/a8-design-patterns/docs/gof-factory-method.mmd))

| Role | Class | File |
|---|---|---|
| Creator (abstract) | `ServiceFactory` | `src/lfx/src/lfx/services/factory.py` |
| Concrete creator | `StorageServiceFactory` | `src/backend/base/langflow/services/storage/factory.py:10` |
| Product (abstract) | `StorageService` | `src/backend/base/langflow/services/storage/service.py:29` |
| Concrete products | `LocalStorageService`, `S3StorageService` | `storage/local.py:25`, `storage/s3.py:25` |
| Client | `ServiceManager` | `src/lfx/src/lfx/services/manager.py` |

```mermaid
classDiagram
    class ServiceFactory {
        <<abstract>>
        +service_class
        +dependencies: list
        +create(kwargs) Service*
    }
    class StorageServiceFactory {
        +create(session_service, settings_service) StorageService
    }
    class Service {
        <<abstract>>
    }
    class StorageService {
        <<abstract>>
        +save_file(flow_id, file_name, data)*
        +get_file(flow_id, file_name) bytes*
        +list_files(flow_id) list~str~*
        +delete_file(flow_id, file_name)*
    }
    class LocalStorageService
    class S3StorageService
    class ServiceManager {
        -services: dict
        -factories: dict
        +get(service_name) Service
        -_create_service_from_factory(service_name)
    }
    ServiceFactory <|-- StorageServiceFactory
    Service <|-- StorageService
    StorageService <|-- LocalStorageService
    StorageService <|-- S3StorageService
    ServiceManager --> ServiceFactory : calls create()
    StorageServiceFactory ..> LocalStorageService : creates
    StorageServiceFactory ..> S3StorageService : creates
```

```python
# src/lfx/src/lfx/services/manager.py
def get(self, service_name: ServiceType, default: ServiceFactory | None = None) -> Service:
    with self.keyed_lock.lock(service_name):
        if service_name not in self.services:
            self._create_service(service_name, default)
        return self.services[service_name]
```
```python
# src/backend/base/langflow/services/storage/factory.py
def create(self, session_service: SessionService, settings_service: SettingsService):
    storage_type = settings_service.settings.storage_type
    if storage_type.lower() == "local":
        from .local import LocalStorageService
        return LocalStorageService(session_service, settings_service)
    if storage_type.lower() == "s3":
        from .s3 import S3StorageService
        return S3StorageService(session_service, settings_service)
```

**Problem it solves here:** Langflow can store files on local disk or in S3, and many route handlers need storage (upload, download, list, delete). Without a factory, each of those handlers would need its own `if storage_type == "s3"` check to decide which class to build, so the same conditional would be copied across the API layer. Instead, a handler just asks `ServiceManager` for the storage service, and `StorageServiceFactory.create()` makes that decision once, in one place, by reading the `storage_type` setting. Switching Langflow from local storage to S3 is a settings change, not a code change, and the route handlers never name `LocalStorageService` or `S3StorageService`, so they work the same no matter where files are stored. `ServiceManager` also creates each service's dependencies first (storage needs the session and settings services) and only builds a service the first time it is requested, so handlers never have to set any of that up themselves.

### 1c. Adapter: `ComponentToolkit` / `ComponentStructuredTool` (source: [`gof-adapter.mmd`](https://github.com/ava33333/langflow/blob/a8-design-patterns/docs/gof-adapter.mmd))

| Role | Class | File |
|---|---|---|
| Target | `StructuredTool` (LangChain) | external library |
| Adaptee | `Component` | `src/lfx/src/lfx/custom/custom_component/component.py` |
| Adapter | `ComponentStructuredTool` | `src/lfx/src/lfx/base/tools/component_tool.py:37` |
| Builds the adapters | `ComponentToolkit.get_tools()` | `component_tool.py:283`, `:322` |
| Client | the Agent (calls tools through the `StructuredTool` interface) | |

```mermaid
classDiagram
    class StructuredTool {
        <<LangChain>>
        +name: str
        +description: str
        +args_schema
        +_run(args, kwargs)
        +_arun(args, kwargs)
    }
    class ComponentStructuredTool {
        +response_format: str
        +_run(args, config, run_manager, kwargs) tuple
        +_arun(args, config, run_manager, kwargs) tuple
    }
    class ComponentToolkit {
        +component: Component
        +get_tools(...) list~StructuredTool~
    }
    class Component {
        +inputs: list
        +outputs: list
    }
    StructuredTool <|-- ComponentStructuredTool
    ComponentToolkit --> Component : wraps
    ComponentToolkit ..> ComponentStructuredTool : creates
```

```python
# src/lfx/src/lfx/base/tools/component_tool.py
class ComponentStructuredTool(StructuredTool):
    """StructuredTool that keeps JSON-safe component results as LangChain artifacts."""
```
```python
# inside ComponentToolkit.get_tools()
tools.append(
    ComponentStructuredTool(
        name=formatted_name,
        description=build_description(self.component, output),
        coroutine=_build_output_async_function(self.component, output_method, event_manager, TOOL_OUTPUT_NAME),
        args_schema=args_schema,
        ...
    )
)
```

**Problem it solves here:** Langflow lets you switch almost any component into "Tool Mode" so an Agent can call it. The Agent comes from LangChain and only knows how to call a `StructuredTool` (a name, a description, an argument schema and a `run` method), while a Langflow `Component` has `inputs`, `outputs` and output methods instead. `ComponentToolkit.get_tools()` wraps each component output in a `ComponentStructuredTool`, which looks like a normal LangChain tool to the Agent and calls the component's own method when the Agent runs it. Neither side had to change. Without the adapter, every component would need its own hand-written LangChain tool wrapper, and new components would not work as agent tools until someone wrote one.

## Part 2: A Missing Pattern

**Location:** `StorageServiceFactory.create()` (`src/backend/base/langflow/services/storage/factory.py`)

**The problem today:** `create()` picks the storage backend with a chain of `if storage_type == "local"` / `if storage_type == "s3"` checks. This is "a class that must change whenever a new case is added": adding a new backend such as GCS or Azure Blob means opening `create()` and adding another `if`, which edits code that already works for local and S3 and risks breaking it.

**The pattern that fixes it:** the factory only applied Factory Method halfway. The creation decision was still a hard-coded conditional. Finishing it with a registry (a dictionary that maps each `storage_type` to the class that builds it) means `create()` just looks the setting up, and new backends plug in by registering themselves instead of editing the factory.

**GRASP:** the conditional violates **Protected Variations**: the list of storage backends is a known point of change, and right now that change lands directly inside `create()`. The registry restores Protected Variations (with **Polymorphism**, since every backend is a `StorageService` that `create()` builds the same way): `create()` is now protected from changes to the list of backends.

## Part 3: Implementation

**Commit:** [`A8: Apply Factory Method registry to StorageServiceFactory`](https://github.com/ava33333/langflow/commit/d26ab74564)

### Before

```python
# src/backend/base/langflow/services/storage/factory.py
def create(self, session_service: SessionService, settings_service: SettingsService):
    storage_type = settings_service.settings.storage_type
    if storage_type.lower() == "local":
        from .local import LocalStorageService

        return LocalStorageService(session_service, settings_service)
    if storage_type.lower() == "s3":
        from .s3 import S3StorageService

        return S3StorageService(session_service, settings_service)
    logger.warning(f"Storage type {storage_type} not supported. Using local storage.")
    from .local import LocalStorageService

    return LocalStorageService(session_service, settings_service)
```

### After

```python
_STORAGE_BACKENDS: dict[str, Callable[[], type[StorageService]]] = {
    "local": _load_local,
    "s3": _load_s3,
}


def register_storage_backend(storage_type: str, loader: Callable[[], type[StorageService]]) -> None:
    """Register a storage backend so StorageServiceFactory can create it without being edited."""
    _STORAGE_BACKENDS[storage_type.lower()] = loader


class StorageServiceFactory(ServiceFactory):
    @override
    def create(self, session_service: SessionService, settings_service: SettingsService):
        storage_type = settings_service.settings.storage_type.lower()
        loader = _STORAGE_BACKENDS.get(storage_type)
        if loader is None:
            logger.warning(f"Storage type {storage_type} not supported. Using local storage.")
            loader = _STORAGE_BACKENDS[DEFAULT_STORAGE_TYPE]
        storage_class = loader()
        return storage_class(session_service, settings_service)
```

`_load_local` and `_load_s3` are small functions that import and return `LocalStorageService` and `S3StorageService`, so S3's libraries are still only imported when S3 is selected.

**What is now easier to change:** adding a new storage backend no longer means editing `create()`. You add one entry to `_STORAGE_BACKENDS` or call `register_storage_backend()`, so there is less chance of breaking local or S3 storage when something new is added. (The file is not shorter or faster; the benefit is that `create()` never has to change.)

**Verified:** the storage unit tests and the CLI preflight tests (which create the storage service) pass.

## Part 4: GRASP Refactoring

**Commit:** [`A8: Refactor build_flow to apply Controller`](https://github.com/ava33333/langflow/commit/eac026da7c)

**What moved and why:** the "load the user's flow, or else any PUBLIC flow" query was written out inside two route handlers, `build_flow` in `api/v1/chat.py` and `_get_authorized_voice_flow` in `api/v1/voice_mode.py`. It moved into one helper, `_read_flow_or_public()` in `api/v1/flows_helpers.py`, next to the existing `_read_flow()`. The route handlers now just receive the request and delegate, which is what a GRASP **Controller** should do, and the public-flow visibility rule lives in one place, so a policy change is made once instead of in every handler that copied it.

```python
# Before (in both chat.py and voice_mode.py)
flow = await _read_flow(session, flow_id, current_user.id)
if flow is None:
    public_stmt = select(Flow).where(
        Flow.id == flow_id,
        Flow.access_type == AccessTypeEnum.PUBLIC,
    )
    flow = (await session.exec(public_stmt)).first()

# After (in both handlers)
flow = await _read_flow_or_public(session, flow_id, current_user.id)
```

**Verified:** the voice-mode authorization tests and the chat endpoint tests pass.

## Part 5: GoF and GRASP

GRASP principles help decide which class should be responsible for something, while GoF patterns are named, reusable designs for carrying that decision out. GRASP usually points out the problem and GoF gives a known way to fix it. In Langflow, applying Protected Variations to `StorageServiceFactory` raised the question "how do we stop `create()` from changing every time a storage backend is added?" The answer was a GoF pattern: finishing the Factory Method with a registry, so `create()` looks the backend up instead of hard-coding it. The same link shows up in Template Method: Polymorphism says each LLM provider should be responsible for building its own model, and Template Method is the named structure (`text_response()` calling `build_model()`) that makes that work across every provider.

## Part 6: Presentation Notes (for me, 2 minutes)

- Pattern to show: Template Method (`LCModelComponent.text_response()` calls each provider's `build_model()`)
- Commit diff to open: `A8: Apply Factory Method registry to StorageServiceFactory`
- One sentence on what is easier now: Before, adding a new storage backend meant editing the factory's if-chain. Now you register it in a dictionary and the factory itself never changes.

## AI Use Log

<!-- Draft: edit to match your usual format. -->

| Tool | What I used it for | What I did myself |
|---|---|---|
| Claude Code (Claude Opus 5.5) | Found the three GoF patterns and their file locations; explained Template Method, Factory Method and Adapter; created the page skeleton and code snippets; wrote the 1b, 1c, Part 2, Part 4 and Part 5 text and the diagram arrows; wrote both code changes and updated the voice-mode tests; ran the tests | Chose the patterns after the explanations; explained Template Method and the storage registry in my own words (used in 1a and Part 3); made and pushed the commits; reviewed and edited the page |

**Verification:** I read each code change and the diff before committing, and the related unit tests passed before pushing.
