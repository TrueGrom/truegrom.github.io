---
layout: default
title: FdKit — Android Fast Development Kit
---

## FdKit — Android Fast Development Kit

[![Maven Central](https://img.shields.io/maven-central/v/io.github.truegrom/bom?label=release)](https://central.sonatype.com/artifact/io.github.truegrom/bom)
![Snapshot](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fcentral.sonatype.com%2Frepository%2Fmaven-snapshots%2Fio%2Fgithub%2Ftruegrom%2Fbom%2Fmaven-metadata.xml&label=snapshot)

Modular Android SDK with state, networking, logging, and slot-based Compose UI.

**Minimum Android version:** FdKit 0.3.1 requires **Android 8.0 (API 26)**. Support for
**Android 7.0 (API 24)** is pending a Maven Central release.

Example — declare the BOM once, then add only the modules you need:

```kotlin
dependencies {
    implementation(platform("io.github.truegrom:bom:<version>"))

    implementation("io.github.truegrom:utils")       // Result/Either/Value, coroutine helpers
    implementation("io.github.truegrom:state")       // StateViewModel, RemoteData, traits, errors
    implementation("io.github.truegrom:viewmodel")   // BaseViewModel (task/uniqueTask)
    implementation("io.github.truegrom:repository")  // BaseRepository, BaseDispatchers
    implementation("io.github.truegrom:logging")     // FdkLog, LogSink, Timber backend
    implementation("io.github.truegrom:http-error")  // HttpError hierarchy, HttpErrorMapper
    implementation("io.github.truegrom:network")     // Ktor HttpClient (@BaseHttp)
    implementation("io.github.truegrom:crypto")      // CryptoManager (Tink + Keystore)
    implementation("io.github.truegrom:datetime")    // java.time format extensions
    implementation("io.github.truegrom:ui-kit")      // Compose primitives, localized formatters
    implementation("io.github.truegrom:screen")      // FdKit* screen scaffolding
}
```

- [All artifacts on Maven Central](https://central.sonatype.com/namespace/io.github.truegrom)
- [BOM](https://central.sonatype.com/artifact/io.github.truegrom/bom)
- [Using FdKit — Agent Skill]({{ "/fdkit-agent-skill.html" | relative_url }}) — guide for AI coding agents

Notable capabilities:

- **Paged lists and grids** — `PagingContent` / `PagingGridContent` (same slot DSL). Loaded items
  stay on screen; a failed refresh is a `RefreshError` banner, not a full-screen stub. Rows the
  pager inserts (date dividers) can span the full grid width via `itemSpan`.
- **Opt-in HTTP retries** — off by default. Bind `HttpRetryConfig` when you actually want backoff.

Recipes, bindings, and slot names live in the [agent skill]({{ "/fdkit-agent-skill.html" | relative_url }}).

## Example — simple screen

Minimal slice: `RemoteData` in state → `StateViewModel` load → `Fetchable` on the screen.

```kotlin
data class User(
    val id: Id,
    val name: String,
) {
    @JvmInline value class Id(val value: Long)
}

data class UserState(
    override val remoteData: RemoteData<User> = RemoteData.loading(),
) : RemoteDataState<UserState, User> {
    override fun withRemoteData(remoteData: RemoteData<User>) = copy(remoteData = remoteData)
}

class UserStateBuilder(override val initial: UserState) :
    BaseStateBuilder<UserState>(),
    RemoteDataOps<UserState, User>

@HiltViewModel
class UserViewModel @Inject constructor(
    private val repository: UserRepository,
) : StateViewModel<UserState, UserStateBuilder>(
    MutableStateOwner { UserState() },
    ::UserStateBuilder,
), ErrorManager<Nothing> by MutableErrorManager() {

    init { load() }

    private suspend fun fetchData(): Result<Unit> = runCatchingRethrowCancellation {
        val user = repository.user()
        state { fetched(user) }
    }

    fun load() = uniqueTask("load") {
        state { loading() }
        fetchData() handledError { state { failed(it) } }
    }
}

@Composable
fun UserScreen(onBack: () -> Unit) = ViewModelScreen<UserViewModel> {
    ErrorEffects()

    FdKitBaseScaffold(
        topBar = {
            FdKitTopBarTextTitle(
                title = stringResource(R.string.user_title),
                onNavigateBack = onBack,
            )
        },
    ) {
        viewModel.Fetchable<User, UserState> {
            retry { viewModel.load() }      // app-wide error UI, wired to retry
            Fetched { user ->
                FdKitScreenColumn {
                    Text(user.name)
                }
            }
            Loading {
                // Here’s your awesome loader.
            }
            // Or your own error stub instead of retry { } — they fill the same slot, last one wins:
            // Error { e -> ... }
        }
    }
}
```
