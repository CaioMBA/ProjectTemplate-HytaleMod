# Examples shipped with the template

Each one shows one kind of component. Delete what you do not need; `ModRuntimeTest` and the
architecture tests tell you if something still depends on it.

| File | Kind | What it shows |
|---|---|---|
| `application/greeting/GreetingService.java` | service + API | `Result` errors, events, ports, capabilities, `@AutoService(GreetingApi.class)` |
| `application/greeting/GreetCommand.java` | `ModCommand` | `/greet <player>`: argument, permission, player-only, `Result` → reply |
| `application/greeting/WelcomeOnJoin.java` | `ModEventHandler` | welcome message on `PlayerJoined`, controlled by `Settings.json` |
| `application/placeholders/PlaceholdersModule.java` | `FeatureModule` | checks a capability in `start()` |
| `application/persistence/PlayerDataFlushTask.java` | `ModTask` | saves player data every 5 minutes and at shutdown |
| `application/runtime/TemplateApiService.java` | API entry | implements `TemplateApi` from the services |
| `infrastructure/platforms/placeholderapi/` | `ModPlatform` | inbound `Placeholders`, outbound `%hytaletemplate_*%` |

## Trying it

1. `./gradlew runServer` and join `localhost`.
2. You get `Welcome to the server, <name>!`.
3. With a second player online: `/greet <name>`. Unknown names, yourself or an empty name give red
   errors.
4. `Settings.json` in the mod's data folder controls the texts:

```json
{
  "WelcomeEnabled": true,
  "WelcomeMessage": "Welcome to the server, {player}!",
  "GreetingFormat": "{sender} says hello to you, {target}!"
}
```

The permission for `/greet` is `<base permission>.greet`; operators have it. Grant it with `/perm`.
