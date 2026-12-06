# ASP.NET Core with .NET 8

A learning project built while following **Julio Casal**'s ASP.NET Core course on YouTube.

📺 Course playlist: [ASP.NET Core with .NET 8 — Julio Casal](https://www.youtube.com/watch?v=AhAxLiGC7Pc&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1)

## About

This repository contains the code written step by step alongside the videos, covering how to build a web API with ASP.NET Core and .NET 8.

The project is **GameStore.Api**, a REST API for a game store, built on the **ASP.NET Core Empty** template and grown step by step through the course.

## What is a REST API?

### Why apps need an API

Think about the apps on your phone, like LinkedIn. They show a lot of data: profiles, posts, messages, jobs. That data isn't stored on the phone, for two reasons:

- **There's too much of it.** A phone can't hold everyone's profiles and posts.
- **It has to be fresh.** New posts and messages arrive all the time, and every user needs to see the latest version.

So the data comes from a **server**: a computer that lives somewhere on the internet, in the cloud. The app talks to the server through an **API** (**Application Programming Interface**). The API provides **functions/operations**, called **endpoints** in a web API, that client apps use to interact with the server.

```
 Phone app  ──── request: "give me my feed" ───▶  Server (API)  ──▶  Database
            ◀─── response: posts as JSON ───────
```

The same API usually serves **every client app**: the iOS app, the Android app, the website and the desktop app all talk to the same server. Modern client apps are mostly the user interface, and the API holds the data and the business rules.

### What is REST

**REST** stands for **Representational State Transfer**. It's an **architectural style**: a set of guiding principles that impose conditions on how an API should work. Following them lets us build APIs that are **scalable**, **flexible** and **independent of the technology** used on the client and on the server. For example, a Swift iOS app and a JavaScript website can both use an API written in C#.

The REST principles (constraints):

| Principle | What it means |
| --- | --- |
| **Client-server** | The client (user interface) and the server (data and logic) are separate, so each can change independently. |
| **Stateless** | Each request carries everything the server needs to handle it. The server doesn't remember earlier requests. |
| **Cacheable** | Responses say whether they can be cached, so clients can reuse them and avoid repeated requests. |
| **Uniform interface** | All resources are accessed the same standard way: identified by URIs and handled with standard HTTP methods and representations like JSON. |
| **Layered system** | The client can't tell whether it talks to the server directly or through layers in between, like load balancers, proxies or caches. |
| **Code on demand** (optional) | The server can send code for the client to run, like JavaScript. It's the only optional principle. |

A **REST API**, or **RESTful API**, is an API that conforms to the REST architectural style.

### Resources

A **resource** is any object, document or thing that the API can receive from or send to clients. In **GameStore** the main resource is **games**. In other apps, resources could be songs, users or posts.

### URIs

Resources are hosted on a **domain** and accessed over the **HTTP** or **HTTPS** protocol. Combining these gives a **URI** (**Uniform Resource Identifier**), which clients use to identify and reach the resources of the REST API:

```
https://gamestore.com/games
└─┬─┘   └─────┬─────┘└─┬──┘
scheme     domain     path (resource)
```

- **Scheme:** the protocol, `http` or `https`.
- **Domain:** where the API is hosted, like `gamestore.com` (or `localhost:5277` when running locally).
- **Path:** the resource, like `/games`. A specific game adds its id: `/games/1`.

A URI can have more parts, like a port (`:5277`) or a query string (`?page=2`), but these are the essential elements.

### Naming endpoints

Endpoints follow the REST naming convention: every endpoint is **prefixed with the name of the resource, in the plural**. In GameStore that's **`games`**:

| Endpoint | Meaning |
| --- | --- |
| `GET /games` | All games |
| `GET /games/1` | The game with id `1` |
| `POST /games` | Create a game |
| `PUT /games/1` | Update game `1` |
| `DELETE /games/1` | Delete game `1` |

- **Plural noun:** `/games`, not `/game`. The collection is `games`, and one item is `games/{id}`.
- **No verbs in the URI:** `/games`, not `/getGames` or `/createGame`. The **HTTP method** already says what to do.
- **Same prefix for every operation:** all five endpoints start with `/games`, so clients can easily predict the URIs.

### Interacting with a REST API: requests and responses

Clients interact with a REST API by sending an **HTTP request** to the server. The server handles it and sends back an **HTTP response**.

```
 Client  ──── HTTP request:  GET https://gamestore.com/games ───▶  Server
         ◀─── HTTP response: 200 OK + list of games as JSON ─────
```

**A request** contains:

- **Method:** what to do, like `GET` or `POST`
- **URI:** which resource, like `/games/1`
- **Headers:** extra information, like `Content-Type: application/json`
- **Body** (optional): the data being sent, for example a new game as JSON in a `POST`

**A response** contains:

- **Status:** the first part of the response. It says how the request went (see the table below).
- **Headers:** extra information about the response
- **Body** (optional): the data returned, usually as **JSON**

Common status codes:

| Status | Meaning |
| --- | --- |
| `200 OK` | The request worked, and the body has the result |
| `201 Created` | A new resource was created (after a `POST`) |
| `204 No Content` | The request worked, and there's nothing to return in the body (common after `PUT` and `DELETE`) |
| `400 Bad Request` | The request was invalid, like missing or wrong data |
| `404 Not Found` | The resource doesn't exist, like `/games/999` |
| `500 Internal Server Error` | Something went wrong on the server |

The groups are `2xx` success, `4xx` client error (the request has a problem) and `5xx` server error (the server has a problem).

Servers usually return data as **JSON** (**JavaScript Object Notation**) because it's:

- **Easy to read and write**, for people and for programs
- **Supported by almost every programming language**, so any client (C#, JavaScript, Swift, Kotlin and more) can use it
- **Lightweight**, plain text without much extra syntax

There are two common ways to send information in a request:

- **An identifier in the URI:** add the resource's id to the path to target one specific item. `GET /games` returns all games, and `GET /games/1` returns only the game with id `1`. The same works for `PUT /games/1` and `DELETE /games/1`.
- **Data in the body:** `POST` (create) and `PUT` (update) send the resource's data in the **request body**, usually as JSON. `GET` and `DELETE` normally have no body.

Example: creating a game.

```http
POST https://gamestore.com/games
Content-Type: application/json

{ "name": "Street Fighter II", "genre": "Fighting", "price": 19.99 }
```

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: https://gamestore.com/games/1

{ "id": 1, "name": "Street Fighter II", "genre": "Fighting", "price": 19.99 }
```

**`201 Created`** is the status for a successful `POST`: it means a new resource was created. The response usually includes:

- The **`Location` header** with the URI of the new resource (`/games/1`), so the client knows where to find it
- The **created resource in the body**, including the `id` the server assigned to it

Example: updating a game. `PUT` puts the **id in the URI** (`/games/1`) and the **updated data as JSON in the body**:

```http
PUT https://gamestore.com/games/1
Content-Type: application/json

{ "name": "Street Fighter II Turbo", "genre": "Fighting", "price": 9.99 }
```

```http
HTTP/1.1 204 No Content
```

**`204 No Content`** means the update worked, and the server has nothing to send back in the body. The client already has the data it sent.

Example: deleting a game. `DELETE` only needs the **id in the URI**, with no body:

```http
DELETE https://gamestore.com/games/1
```

```http
HTTP/1.1 204 No Content
```

The game was deleted, and there's nothing left to return, so the response is also **`204 No Content`**.

### HTTP methods

The most common HTTP methods are **`POST`**, **`GET`**, **`PUT`** and **`DELETE`**. Each says what to do with a resource, and together they cover the CRUD operations (Create, Read, Update, Delete):

| Method | Action | Example |
| --- | --- | --- |
| `POST` | Create | `POST /games` adds a new game |
| `GET` | Read | `GET /games` returns all games, `GET /games/1` returns game 1 |
| `PUT` | Update | `PUT /games/1` updates game 1 |
| `DELETE` | Delete | `DELETE /games/1` removes game 1 |

`GameStore.Api` is a REST API like this. Client apps call it to read and manage the store's games, and the course's frontend integration connects a web client to it.

## Solution

The repo uses a **solution** (`GameStore.sln`) to group the different projects that together build the application. Right now it holds just `GameStore.Api`, and more projects can be added to it as the app grows. Opening the solution in VS Code (C# Dev Kit) or Visual Studio loads all its projects at once, and building the solution builds every project in it.

### Solution Explorer

C# Dev Kit adds a **Solution Explorer** view to the VS Code Explorer sidebar. It shows the solution, its projects, and a **Dependencies** node under each project. If it's hidden, right-click the `Explorer` header (or click `···`) and check **Solution Explorer**, or run `.NET: Open Solution` from the Command Palette.

In the course, Julio Casal uses Solution Explorer to show how it helps manage dependencies across the different projects. He's showing the **projects**, because that's where dependencies live, not in the solution:

- **The `.sln`** only lists which projects belong together, so you can build and open them as one unit.
- **Each `.csproj`** stores that project's own dependencies:
  - `<ProjectReference>` for other projects in the solution
  - `<PackageReference>` for NuGet packages
- **Solution Explorer** gives you a visual way to edit those `.csproj` entries. Right-click a project and use **Add Project Reference** or **Add NuGet Package**, then see the result under the project's **Dependencies** node.

## The project file (.csproj)

`GameStore.Api.csproj` is the **project file**. It tells the .NET SDK what kind of project this is and how to build it.

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

| Part | What it means |
| --- | --- |
| `Sdk="Microsoft.NET.Sdk.Web"` | The project type. The **Web SDK** makes this an ASP.NET Core web project, so it references the ASP.NET Core framework and supports web features like `launchSettings.json` and `appsettings.json`. A plain console app or class library uses `Microsoft.NET.Sdk` instead. |
| `<TargetFramework>net8.0</TargetFramework>` | The **target framework**: the .NET version the project builds for and runs on (.NET 8). |
| `<Nullable>enable</Nullable>` | Turns on **nullable reference types**, so the compiler warns about possible `null` values. That's why the editor shows types like `WebApplication?`. |
| `<ImplicitUsings>enable</ImplicitUsings>` | Adds common `using` directives automatically (like `System` and `Microsoft.AspNetCore.Builder`), so `Program.cs` needs no `using` lines at the top. |

As the project grows, the `.csproj` also lists:

- **NuGet packages** (imported libraries), with `<PackageReference Include="..." Version="..." />`, for example Entity Framework Core later in the course
- **Other projects** it depends on, with `<ProjectReference Include="..." />`
- Other **build settings**, like the output type, assembly name or root namespace

You can add packages from the CLI with `dotnet add package <name>`, or from Solution Explorer.

## Building the project

The **build process** turns the code into binaries: it compiles the C# source files into an assembly (`GameStore.Api.dll`) that .NET can run. There are a few ways to start a build:

- **Solution Explorer:** right-click the `GameStore.Api` project and choose **Build** to build just that project.
- **Command Palette:** run `.NET: Build`.
- **CLI:** run `dotnet build` in the project folder.

You can also build **all the projects at once through the solution**:

- **Solution Explorer:** right-click the solution (`GameStore`) and choose **Build**.
- **CLI:** run `dotnet build` in the repo root, where `GameStore.sln` is, or `dotnet build GameStore.sln`.
- **VS Code build task:** press `Cmd+Shift+B` (`Ctrl+Shift+B` on Windows/Linux), or run **Tasks: Run Build Task** from the Command Palette. C# Dev Kit provides `dotnet: build` tasks, so you can pick the solution or a single project from the list without writing a `tasks.json`.

Building the solution builds every project it lists, in the right order based on their project references.

The build output appears in the terminal, ending with the path of the built DLL. `dotnet run` builds the project first too, so you don't need a separate build before running.

## Build output (bin and obj)

Building the project creates two folders inside `GameStore.Api`:

| Folder | What it holds |
| --- | --- |
| `obj/` | **Intermediate/temporary files** used during the build: NuGet restore data (`project.assets.json`), generated source files and partly compiled output. The build uses them to put the final result together and to skip work that hasn't changed. |
| `bin/` | The **final build output**: the compiled **assembly** `GameStore.Api.dll` (your app's code as a DLL), plus the files needed to run it, like copied `appsettings` files and the DLLs of referenced packages. For a Debug build it's in `bin/Debug/net8.0/`. |

Both folders are generated, so they're in `.gitignore` and never committed. It's safe to delete them (or run `dotnet clean`), and the next build creates them again.

## Running and debugging in VS Code

There are several ways to run the application:

- **`F5`**, or **Run > Start Debugging** from the menu bar
- The **Run and Debug** view: click the play-and-bug icon in the Activity Bar (or press `Cmd+Shift+D`, `Ctrl+Shift+D` on Windows/Linux), then click the **Run and Debug** button
- The **Run** (▷) button at the top right of the editor when a C# file like `Program.cs` is open

> **On a Mac, `F5` may open Dictation** (the microphone) instead of starting the debugger, because the top-row keys act as media keys by default. Press **`fn+F5`** instead, or use the Run menu or the Run and Debug view. To make the top row act as `F1`, `F2`, etc. all the time, go to **System Settings > Keyboard > Keyboard Shortcuts > Function Keys** and turn on **Use F1, F2, etc. keys as standard function keys**. The same applies to `Ctrl+F5` and `Shift+F5` below.

Each one starts a **debug session**: VS Code builds the project, runs it and attaches the debugger to it.

### launch.json

Without a `launch.json`, VS Code picks the debugger from the **active file**. If the `.csproj` is open, it looks for an XML debugger and asks "You don't have an extension for debugging XML". For that reason the repo includes `.vscode/launch.json`, which points straight at the C# project:

```json
{
    "name": "C#: GameStore.Api [http]",
    "type": "dotnet",
    "request": "launch",
    "projectPath": "${workspaceFolder}/GameStore.Api/GameStore.Api.csproj",
    "launchConfigurationId": "TargetFramework=;http"
}
```

- **`type: "dotnet"`:** uses the C# Dev Kit debugger.
- **`projectPath`:** the project to build and run.
- **`launchConfigurationId`:** the launch profile from `launchSettings.json` to use (`http` or `https`).

With it, `F5` works no matter which file is open. Pick `C#: GameStore.Api [http]` or `[https]` from the dropdown at the top of the Run and Debug view.

The configurations you can run are the **launch profiles from `launchSettings.json`**, set up in `.vscode/launch.json` (see below). Select one in the dropdown at the top of the **Run and Debug** view, and `F5` runs it:

- `C#: GameStore.Api [http]` runs on `http://localhost:5277`
- `C#: GameStore.Api [https]` runs on `https://localhost:7220` and `http://localhost:5277`

The `IIS Express` profile isn't included, because C# Dev Kit only runs profiles with `commandName` set to `Project`. The app runs with the URLs and environment variables of the profile you pick.

### Breakpoints

A **breakpoint** marks a line where execution should pause. To set one, click in the gutter left of the line number (a red dot appears) or press `F9` on the line. Then, in a debug session, the app **stops at that line at run time**, before running it.

When it stops depends on when that line runs:

- `var app = builder.Build();` runs at **startup**, so the app pauses as soon as it starts.
- The handler `() => "Hello World!"` inside `app.MapGet` runs only when a **request** to `/` arrives. The app pauses when the browser (or REST Client) calls that URL.

While paused, you can:

- See local variables in the **Variables** panel, or hover over a variable in the editor
- Add expressions to the **Watch** panel
- See how execution got there in the **Call Stack** panel
- Evaluate expressions in the **Debug Console**

Breakpoints only work in a debug session. With **Run Without Debugging** (`Ctrl+F5`), the app ignores them.

| Shortcut | What it does |
| --- | --- |
| `F5` | Start debugging, or continue to the next breakpoint when paused |
| `Ctrl+F5` | Run without debugging |
| `Shift+F5` | Stop the debug session |
| `F9` | Toggle a breakpoint on the current line |
| `F10` | Step over: run the current line and stop at the next one |
| `F11` | Step into: go inside the method called on the current line |
| `Shift+F11` | Step out: finish the current method and return to its caller |

On a Mac, add `fn` to these keys unless the top row is set to standard function keys.

### Running without debugging

To run the app without a debug session (breakpoints are ignored, and it starts a bit faster), use one of these:

- **Solution Explorer:** right-click the `GameStore.Api` project and choose **Debug > Start without Debugging**. (**Debug > Start New Instance** starts it with debugging instead.)
- **Shortcut:** `Ctrl+F5` (same on macOS).
- **Menu bar:** **Run > Run Without Debugging**.
- **CLI:** in the terminal, go into the project folder and run it:

  ```bash
  cd GameStore.Api
  dotnet run
  ```

  This builds and runs the app with **no debugger attached**, using the first launch profile (`http`). The terminal shows `Now listening on: http://localhost:5277` once it's ready. Add `--launch-profile https` to use HTTPS.

### Stopping the app

- **Started from VS Code** (`F5`, Run and Debug, or ▷): press **`Shift+F5`**, or click the red square **Stop** button in the debug toolbar at the top of the editor.
- **Started with `dotnet run` in a terminal:** press **`Ctrl+C`** in that terminal (`Ctrl`, not `Cmd`, on macOS too).

The `http` and `https` profiles have `launchBrowser` set to `false`, so no browser opens when the app starts. The API is called with REST Client instead (see `games.http`). Set it to `true` if you want a browser to open on the app's URL.

## DTOs (Data Transfer Objects)

The API needs a way to represent the resources it manages, **games** in this case. For that it uses **DTOs**.

A **DTO** (**Data Transfer Object**) is an object that carries data between processes or applications. It encapsulates data in a simple, standardized format that can be easily transmitted across the different layers of an application, or across different applications. In a REST API, DTOs define the **contract** with clients: the shape of the JSON the API sends and receives.

The DTOs live in a `Dtos` folder. Naming it **`Contracts`** instead is also totally fine and common, because a DTO can be considered a **contract between the client and the server**: it represents the shared agreement about how the data will be transferred and used.

`Dtos/GameDto.cs` defines the properties of a game:

```csharp
namespace GameStore.Api.Dtos;

public record class GameDto(
    int Id,
    string Name,
    string Genre,
    decimal Price,
    DateOnly ReleaseDate);
```

| Property | Type | Example |
| --- | --- | --- |
| `Id` | `int` | `1` |
| `Name` | `string` | `"Street Fighter II"` |
| `Genre` | `string` | `"Fighting"` |
| `Price` | `decimal` | `19.99` |
| `ReleaseDate` | `DateOnly` | `1992-07-15` |

### CreateGameDto

`GameDto` represents a game the API **sends**. For the `POST` endpoint, the API also needs a representation of the game it **receives** from the client. That's `Dtos/CreateGameDto.cs`:

```csharp
namespace GameStore.Api.Dtos;

public record class CreateGameDto(
    string Name,
    string Genre,
    decimal Price,
    DateOnly ReleaseDate);
```

It has the same properties as `GameDto` **except `Id`**. (Later, once the endpoint saves to the database, `Genre` is replaced by `int GenreId`; see [Creating entities in the `POST` endpoint](#creating-entities-in-the-post-endpoint).) The client doesn't choose the id of a new game: the server assigns it when it creates the game, and returns it in the `201 Created` response.

A `POST /games` request body matches this DTO:

```json
{ "name": "Minecraft", "genre": "Kids and Family", "price": 19.99, "releaseDate": "2011-11-18" }
```

### UpdateGameDto

For the `PUT` endpoint, the client sends the updated game data. That payload is `Dtos/UpdateGameDto.cs`:

```csharp
namespace GameStore.Api.Dtos;

public record class UpdateGameDto(
    string Name,
    string Genre,
    decimal Price,
    DateOnly ReleaseDate
);
```

Like `CreateGameDto`, it has **no `Id`**: the id of the game being updated comes from the URI (`PUT /games/1`), not from the body.

`PUT /games/1` means **"replace the game with id 1 with whatever I'm sending"**. `PUT` is a **full replacement**: the client sends the complete resource, and every property is overwritten with the values in the body. A property left out of the body isn't kept; it's replaced too (with an empty or default value). To change only some properties, the HTTP method is `PATCH` (partial update), which this course doesn't use.

`UpdateGameDto` has the same properties as `CreateGameDto` right now, but it's still a separate record. The convention is to **keep contracts separate, with one DTO per operation**:

- Each operation can **change on its own**. For example, the update might later allow fewer fields, or create might need a field update doesn't, without one affecting the other.
- The name says what each DTO is for, so the code is easier to read.

| DTO | Used by | Direction |
| --- | --- | --- |
| `GameDto` | `GET` responses, `POST` response | API → client |
| `CreateGameDto` | `POST /games` request body | Client → API |
| `UpdateGameDto` | `PUT /games/{id}` request body | Client → API |

### Why a record instead of a standard class

`GameDto` is a **record** (`record class`) instead of a standard class. Records have many benefits, and two of them make them very useful for DTOs:

- **Immutable by default:** a record's properties are set once, usually when the record is created, and can't be changed after that. That's a perfect fit for DTOs, which carry data from one point to another without needing to modify it.
- **Less boilerplate:** a class meant only for holding data needs a lot of code. A record defines all its properties in a single declaration (the parameters in parentheses become properties), which keeps the code base simpler and more readable.

The same DTO as a standard class would look like this:

```csharp
public class GameDto
{
    public GameDto(int id, string name, string genre, decimal price, DateOnly releaseDate)
    {
        Id = id;
        Name = name;
        Genre = genre;
        Price = price;
        ReleaseDate = releaseDate;
    }

    public int Id { get; }
    public string Name { get; }
    public string Genre { get; }
    public decimal Price { get; }
    public DateOnly ReleaseDate { get; }
}
```

A positional record doesn't need **curly braces** to declare its properties. The parameters in parentheses become the properties, and the declaration ends with a semicolon (`;`). Braces are only needed to add extra members, like methods or additional properties:

```csharp
public record class GameDto(int Id, string Name)
{
    public string DisplayName => $"#{Id} {Name}";
}
```

Compared to the standard class above, the record does everything in one declaration, and it also compares two records by their values: two `GameDto`s with the same data are equal.

### Property types

- **`decimal`** is used for money because it's exact, unlike `double`. **`DateOnly`** stores just a date, with no time.

When the API returns a `GameDto`, ASP.NET Core turns it into JSON automatically:

```json
{ "id": 1, "name": "Street Fighter II", "genre": "Fighting", "price": 19.99, "releaseDate": "1992-07-15" }
```

## Calling the API with REST Client (games.http)

The browser isn't the best way to interact with the API. It only sends `GET` requests from the address bar, so you can't easily send a `POST`, `PUT` or `DELETE` with a JSON body.

Instead, the project has a **`games.http`** file (`GameStore.Api/games.http`). The **REST Client** extension lets you write HTTP requests in this file and send them right from VS Code:

```http
GET http://localhost:5277/
```

How to use it:

1. Start the app (`F5`, `Ctrl+F5` or `dotnet run`).
2. Open `games.http`. A **Send Request** link appears above each request.
3. Send the request in any of these ways:
   - Click the **Send Request** link above the request.
   - Right-click on the line with the HTTP method (like `GET`) and choose **Send Request**.
   - Put the cursor on the request and press `Cmd+Alt+R` on macOS (`Ctrl+Alt+R` on Windows/Linux).
   - Run **Rest Client: Send Request** from the Command Palette.

   The response, with its status, headers and body, opens in a panel beside the file.

This is a much better way to interact with the API than the browser: every request is saved in the file, any HTTP method works, and the full response is shown.

To put several requests in one file, separate them with a line starting with `###`. Requests can include headers and a JSON body:

```http
GET http://localhost:5277/games

###

POST http://localhost:5277/games
Content-Type: application/json

{ "name": "Street Fighter II", "genre": "Fighting", "price": 19.99 }
```

## Configuration (appsettings.json)

The `appsettings` files hold the app's **configuration**: settings that can change from one environment to another (development, staging, production) without changing code. Examples are log levels, allowed hosts and, later in the course, the database connection string.

| File | When it's used |
| --- | --- |
| `appsettings.json` | Base settings, loaded in **every** environment |
| `appsettings.Development.json` | Loaded only in the **Development** environment, on top of `appsettings.json` |

- **Which environment:** set by the `ASPNETCORE_ENVIRONMENT` environment variable. `Properties/launchSettings.json` sets it to `Development` when you run the app locally with `dotnet run`.
- **Overrides:** an environment file only needs the settings that differ. Any key it repeats replaces the value from `appsettings.json`. Other environments work the same way, like `appsettings.Production.json`.
- **Loading:** `WebApplication.CreateBuilder(args)` loads these files automatically, and the values are available through `builder.Configuration`.

Configuration can also come from other sources, which override the JSON files in this order (later wins): `appsettings.json` → `appsettings.{Environment}.json` → user secrets (Development only) → environment variables → command-line arguments.

### Log levels

The **`Logging:LogLevel`** section sets how much the app logs. Each entry is a **category** (usually a namespace) and the **minimum severity** to show for it:

```json
"Logging": {
  "LogLevel": {
    "Default": "Information",
    "Microsoft.AspNetCore": "Warning",
    "Microsoft.EntityFrameworkCore.Database.Command": "Warning"
  }
}
```

| Level | Meaning |
| --- | --- |
| `Trace` | Most detailed, for deep debugging |
| `Debug` | Detailed information for development |
| `Information` | General flow of the app |
| `Warning` | Something unexpected, but the app keeps working |
| `Error` | An operation failed |
| `Critical` | A failure that needs immediate attention, like the app crashing |
| `None` | No logs at all |

A level shows itself and everything **more severe**: `Warning` shows warnings, errors and critical logs, but not information logs.

- **`Default`** applies to every category that has no entry of its own.
- The **most specific** matching category wins: `Microsoft.EntityFrameworkCore.Database.Command` beats `Default`.

**Simpler startup logs.** EF Core logs every SQL command it runs at `Information` level, under the **`Microsoft.EntityFrameworkCore.Database.Command`** category. When the migrations run at startup, that's every `CREATE TABLE` and the queries on `__EFMigrationsHistory`, which fills the terminal each time the app starts. The entry `"Microsoft.EntityFrameworkCore.Database.Command": "Warning"` configures a different log level for **that very specific namespace**: only warnings, errors and critical logs about database commands are shown, not the information logs. Everything else keeps its own level.

With the entry, starting the app with an empty database only logs the **"Applying migration"** line, followed by the usual startup lines (the URL the app listens on, and so on). That's much simpler and cleaner than every SQL command. The entry is **optional**: it only keeps the command line as clean as possible, and it can be removed (or set to `Information`) when it's useful to see the SQL that EF Core runs.

## Launch profiles (launchSettings.json)

`Properties/launchSettings.json` defines **launch profiles**. Each profile is a set of settings for running the app **locally**: which URLs it listens on, which environment variables it gets, and whether a browser opens. It's only used on your machine, not when the app is deployed.

| Profile | URL(s) | What it does |
| --- | --- | --- |
| `http` | `http://localhost:5277` | Runs the app with the Kestrel web server over plain HTTP |
| `https` | `https://localhost:7220` and `http://localhost:5277` | Runs the app with Kestrel over HTTPS, and HTTP too |
| `IIS Express` | `http://localhost:51787` (SSL port `44312`) | Runs the app behind IIS Express, which is Windows and Visual Studio only. The `iisSettings` section configures it. |

The settings inside each profile:

- **`commandName`:** how the app is started. `Project` runs it directly with Kestrel (like `dotnet run`), and `IISExpress` runs it behind IIS Express.
- **`applicationUrl`:** the URL(s) the app listens on.
- **`environmentVariables`:** variables set for the run. All three profiles set `ASPNETCORE_ENVIRONMENT` to `Development`, which is why `appsettings.Development.json` is loaded.
- **`launchBrowser`:** when `true`, opens a browser when the app starts from VS Code or Visual Studio (`F5`). It's set to `false` in the `http` and `https` profiles, since REST Client is used to call the API. `dotnet run` never opens a browser.
- **`dotnetRunMessages`:** shows extra startup messages in the terminal when using `dotnet run`.

`dotnet run` uses the first profile, `http`. To pick another, run `dotnet run --launch-profile https`.

### How `ASPNETCORE_ENVIRONMENT` reaches the app

The app itself never reads `launchSettings.json`. It happens in two steps:

1. **The tool that starts the app** (`dotnet run`, VS Code or Visual Studio) reads the chosen profile and sets its `environmentVariables`, like `ASPNETCORE_ENVIRONMENT=Development`, on the app's process.
2. **ASP.NET Core** reads `ASPNETCORE_ENVIRONMENT` from the process's environment variables when `WebApplication.CreateBuilder(args)` runs. It uses the value to pick the environment, for example to load `appsettings.Development.json`. The current environment is available as `app.Environment`.

If `ASPNETCORE_ENVIRONMENT` isn't set, the environment defaults to **Production**. That's what happens when the app is deployed, since `launchSettings.json` isn't used there.

### HTTP vs HTTPS

- **HTTP** sends requests and responses as plain text, so anyone on the network could read or change them.
- **HTTPS** is HTTP encrypted with **TLS**, which keeps traffic private and proves the server is who it claims to be. It's what real apps use in production.

Locally, HTTPS needs the .NET **development certificate**. Run `dotnet dev-certs https --trust` once so your browser trusts it.

## Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello World!");

app.Run();
```

- `WebApplication.CreateBuilder(args)` creates a builder that sets up configuration, logging and services.
- `builder.Build()` creates the `WebApplication`, stored in `app`.
- `app.MapGet(...)` maps an endpoint: a `GET` request to `/` returns `"Hello World!"`.
- `app.Run()` starts the app and listens for HTTP requests.

### In-memory list of games

Before using a database, `Program.cs` keeps the games in an **in-memory list** of `GameDto`:

```csharp
using GameStore.Api.Dtos;

// ...

List<GameDto> games = [
    new (
        1,
        "Street Fighter II",
        "Fighting",
        19.99M,
        new DateOnly(1992, 7, 15)),
    new (
        2,
        "Final Fantasy XIV",
        "Roleplaying",
        59.99M,
        new DateOnly(2010, 9, 30)),
    new (
        3,
        "FIFA 23",
        "Sports",
        69.99M,
        new DateOnly(2022, 9, 27))
];
```

- **`using GameStore.Api.Dtos;`** imports the namespace where `GameDto` lives.
- **`[ ... ]`** is a **collection expression** (C# 12), a short way to create the list.
- **`new (...)`** is a **target-typed `new`**: the type (`GameDto`) is known from the list, so it doesn't need to be repeated. The values go in the order of the record's parameters: `Id`, `Name`, `Genre`, `Price`, `ReleaseDate`.
- **`19.99M`:** the `M` suffix tells the compiler the number is a `decimal`. Without it, the compiler reads `19.99` as a `double` (the default for numbers with a decimal point). A `double` isn't converted to `decimal` automatically, so `Price` would get a compile error: *Literal of type double cannot be implicitly converted to type 'decimal'; use an 'M' suffix to create a literal of this type*.

The list lives in the app's memory, so any changes are lost when the app stops. It will be replaced by a database with Entity Framework Core later in the course.

#### Concurrency

This list wouldn't be safe in production, because **`List<T>` isn't thread-safe**. ASP.NET Core handles requests in parallel on multiple threads, so several requests can change the list at the same time:

- Two `PUT` requests for the same game can overwrite each other, and one update is lost.
- Two `POST` requests can both read `games.Count + 1` and create two games with the **same id**.
- A `POST` adding a game while another request reads or changes the list can corrupt it or throw an error.

Thread-safe alternatives exist, like the collections in `System.Collections.Concurrent` (`ConcurrentBag<T>`, or `ConcurrentDictionary<int, GameDto>` keyed by id, which fits replacing a game by id better), or a `lock` around each change. In a real app, the database handles concurrent changes.

The in-memory list is only a **starting point** to get the API working, so it stays as it is for now.

### `app` is the host

`app` is our **host**. It's a `WebApplication`, which does three jobs at once:

- **Host** (`IHost`): runs the app, starts the web server (Kestrel) and manages the app's lifetime.
- **Request pipeline** (`IApplicationBuilder`): where you add middleware.
- **Endpoint routing** (`IEndpointRouteBuilder`): where you map endpoints like `MapGet`.

> Hovering `app` in VS Code shows `WebApplication? app`. The `?` appears because `var` is always inferred as nullable for reference types. The hover also says `'app' is not null here`, so there's nothing to fix.

### Minimal APIs

Building endpoints like this is called **Minimal APIs**, added in .NET 6:

```csharp
app.MapGet("/", () => "Hello World!");
```

#### What they are and what they're for

**Minimal APIs** are a way to build HTTP APIs in ASP.NET Core with **as little code and ceremony as possible**. Endpoints are mapped directly on the app (or a route group) with a method call and a function, without classes, base types or attributes. They're made for:

- **REST APIs and microservices** that mostly receive and return JSON
- **Small and focused services**, where a full MVC setup would be more than needed
- **Learning and prototyping**, since a working API fits in a few lines
- **Performance:** they have less overhead than controllers

They're not limited to small apps: with extension methods and route groups, large APIs can be organized into many files.

#### How they're used

Each endpoint is mapped in a single statement with three parts:

- **The HTTP method:** `MapGet`, and also `MapPost`, `MapPut` and `MapDelete`
- **The route:** the URL pattern, like `"/"` or `"/games/{id}"`
- **The handler:** a function (here a lambda, `() => ...`) that runs when a request matches and returns the response

| Method | HTTP method |
| --- | --- |
| `MapGet` | `GET` |
| `MapPost` | `POST` |
| `MapPut` | `PUT` |
| `MapDelete` | `DELETE` |
| `MapPatch` | `PATCH` |
| `MapMethods(route, ["HEAD", ...], handler)` | Any list of methods |
| `MapGroup(prefix)` | Not an endpoint: creates a route group |

The handler can be a lambda, like in this project, or a named method: `app.MapGet("games", GetAllGames);`.

**Where handler parameters come from (parameter binding).** ASP.NET Core fills the handler's parameters automatically:

| Source | How it's chosen | Example |
| --- | --- | --- |
| Route | The name matches a `{placeholder}` in the route | `(int id)` for `games/{id}` |
| Query string | Simple types not in the route | `(int page)` for `/games?page=2` |
| Body (JSON) | Complex types, like DTOs | `(CreateGameDto newGame)` |
| Services | Types registered for dependency injection | a database context, later in the course |
| Special types | Request information | `HttpContext`, `HttpRequest`, `CancellationToken` |

Attributes like `[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromHeader]` and `[FromServices]` can set the source explicitly.

**What a handler can return:**

| Return type | Response |
| --- | --- |
| `string` | `200 OK` with the text (`text/plain`) |
| Any other object, like `GameDto` or `List<GameDto>` | `200 OK` with the object as JSON |
| `IResult`, like `Results.NotFound()` | Whatever that result says: status, headers and body |

**Extra settings on endpoints.** Methods chained after `Map...` configure the endpoint, like `.WithName(...)` (a name for the route), `.WithParameterValidation()` (validation, from `MinimalApis.Extensions`), `.RequireAuthorization()` (only signed-in users) or `.AddEndpointFilter(...)` (code that runs before the handler).

Minimal APIs are **very easy to write and use**. For example, one line returns all the games from the in-memory list:

```csharp
app.MapGet("games", () => games);
```

A `GET /games` request now returns the list as JSON:

```json
[
  { "id": 1, "name": "Street Fighter II", "genre": "Fighting", "price": 19.99, "releaseDate": "1992-07-15" },
  { "id": 2, "name": "Final Fantasy XIV", "genre": "Roleplaying", "price": 59.99, "releaseDate": "2010-09-30" },
  { "id": 3, "name": "FIFA 23", "genre": "Sports", "price": 69.99, "releaseDate": "2022-09-27" }
]
```

To get one game by its id, the route has a **route parameter** in curly braces:

```csharp
// GET /games/{id}
app.MapGet("games/{id}", (int id) => games.Find(game => game.Id == id));
```

- **`{id}`** in the route is a placeholder. For `GET /games/1`, it's `1`.
- ASP.NET Core **binds** the route value to the handler parameter with the same name, `int id`, and converts it to an `int`.
- **`games.Find(...)`** returns the first game whose `Id` matches, or `null` if none does.

When no game has that id, returning `games.Find(...)` directly would send **`200 OK` with a `null` body**. That's wrong: `200` says the request worked, and `null` gives the client nothing useful. The convention when an item isn't found is **`404 Not Found`**:

```csharp
// GET /games/{id}
app.MapGet("games/{id}", (int id) =>
{
    GameDto? game = games.Find(game => game.Id == id);

    return game is null ? Results.NotFound() : Results.Ok(game);
})
.WithName(GetGameEndpointName);
```

- **`GameDto?` instead of `var`:** the variable uses an **explicit type** that matches what `Find` returns. `List<GameDto>.Find` returns `GameDto?`: the game, or `null` if none matches. The `?` marks it as **nullable**. `var` would infer the same type, but writing `GameDto?` makes it clear right away that the result can be `null` and needs the check below.
- **`game is null ? ... : ...`** is the **conditional (ternary) operator**: if the game wasn't found, return `Results.NotFound()` (**`404 Not Found`**). Otherwise return `Results.Ok(game)` (**`200 OK`** with the game as JSON).
- Both branches return an `IResult`, so the handler can send a different status depending on the case.

Both sides of the ternary **must have the same type**. Mixing an `IResult` on one side with the game itself on the other doesn't compile:

```csharp
// ❌ Compile error
return game is null ? Results.NotFound() : game;
```

> CS0173: Type of conditional expression cannot be determined because there is no implicit conversion between 'IResult' and 'GameDto'

That's why the game is wrapped in `Results.Ok(game)`: now both sides are `IResult`, and the handler always returns one type.

To create a game, the `POST` endpoint receives the game in the **request body** and converts the `CreateGameDto` into a `GameDto`:

```csharp
const string GetGameEndpointName = "GetGame";

// GET /games/{id}
app.MapGet("games/{id}", (int id) => games.Find(game => game.Id == id))
    .WithName(GetGameEndpointName);

// POST /games
app.MapPost("games", (CreateGameDto newGame) =>
{
    GameDto game = new(
        games.Count + 1,
        newGame.Name,
        newGame.Genre,
        newGame.Price,
        newGame.ReleaseDate);

    games.Add(game);

    return Results.CreatedAtRoute(GetGameEndpointName, new { id = game.Id }, game);
});
```

- **`(CreateGameDto newGame)`:** a complex type like a DTO is bound from the **request body**. ASP.NET Core deserializes the JSON into a `CreateGameDto`.
- **Converting the DTO:** the API builds a `GameDto` from the `CreateGameDto`, adding the **id** it assigns itself (`games.Count + 1`).
- **`games.Add(game)`** stores the new game in the in-memory list.
- **`.WithName(GetGameEndpointName)`** gives the `GET /games/{id}` endpoint a name, so other endpoints can refer to it. The name is used in **two places**, in `.WithName(...)` and in `Results.CreatedAtRoute(...)`, so it's defined once as a **constant** (`GetGameEndpointName`). That avoids typos and keeps both places in sync: a typo in a plain string would only fail at run time, while a typo in a constant's name is a compile error.
- **`Results.CreatedAtRoute(...)`** returns **`201 Created`** with the new game in the body and a **`Location` header** pointing to it. It builds that URL from the named route and the route values (`new { id = game.Id }`), giving `/games/4`.
- **`new { id = game.Id }`** is an **anonymous type**: an object created on the spot without declaring a class. It's the standard way to pass **route values**. Its property name must match the route parameter: `id` fills the `{id}` in `games/{id}`.
- **The last parameter, `game`,** is the **payload**: the object returned in the **response body**, serialized to JSON. It's optional. Without it, the response is a `201 Created` with only the `Location` header and an empty body.

  | Parameter | Value | Goes into |
  | --- | --- | --- |
  | 1. Route name | `GetGameEndpointName` | Which route builds the `Location` URL |
  | 2. Route values | `new { id = game.Id }` | The `{id}` in that route |
  | 3. Value (payload) | `game` | The response body |

To update a game, the `PUT` endpoint **replaces the game completely**. That's the purpose of `PUT`:

```csharp
// PUT /games/{id}
app.MapPut("games/{id}", (int id, UpdateGameDto updatedGame) =>
{
    var index = games.FindIndex(game => game.Id == id);

    if (index == -1)
    {
        return Results.NotFound();
    }

    games[index] = new GameDto(
        id,
        updatedGame.Name,
        updatedGame.Genre,
        updatedGame.Price,
        updatedGame.ReleaseDate
    );

    return Results.NoContent();
});
```

- **`(int id, UpdateGameDto updatedGame)`:** `id` comes from the **route** (`{id}`), and `updatedGame` comes from the **request body**.
- **`games.FindIndex(...)`** finds the position of the game in the list.
- **`games[index] = new GameDto(...)`** replaces the whole object at that position with a new `GameDto`. It keeps the `id` from the URI and takes everything else from the body. Since `GameDto` is an immutable record, the game is replaced rather than changed property by property.
- **`Results.NoContent()`** returns **`204 No Content`**, the convention for a successful update.

`PUT` faces the same situation as `GET /games/{id}` when the game can't be found. If no game has that id, `FindIndex` returns **`-1`**, and `games[-1]` would throw an `ArgumentOutOfRangeException`, so the client would get a `500 Internal Server Error`. The `if (index == -1)` check returns **`404 Not Found`** first, before touching the list.

In REST terms, `404` isn't clearly the best answer for a `PUT`. The HTTP standard defines `PUT` as "create or replace the resource at this URI", so a `PUT` to an id that doesn't exist could **create** the game there and return **`201 Created`** (often called an **upsert**). That fits APIs where the client chooses the ids. In GameStore the **server assigns the ids**, so letting clients create games at any id they pick doesn't fit well, and `POST /games` is the way to create games. Returning `404 Not Found` keeps things simple and clear for this API.

The other option, creating the game when the `PUT` can't find it, runs into a problem once a database is used. The database generates ids with **auto-increment**, so the new game gets the **next available id**, not necessarily the id in the URI. A `PUT /games/99` could create a game with id `5`. That breaks what `PUT` means ("put this resource **at this URI**"), and the API would have to return `201 Created` with a `Location` of `/games/5`, which is just what `POST` already does. Forcing the database to use the client's id is possible, but it fights the auto-increment and can lead to conflicts.

To delete a game, the `DELETE` endpoint only needs the id from the route:

```csharp
// DELETE /games/{id}
app.MapDelete("games/{id}", (int id) =>
{
    games.RemoveAll(game => game.Id == id);

    return Results.NoContent();
});
```

- **`games.RemoveAll(...)`** removes every game whose `Id` matches. If none matches, it removes nothing and doesn't throw.
- **`Results.NoContent()`** returns **`204 No Content`**. The expectation for a delete is the same as for an update: it worked, and there's nothing to return.

Deleting an id that doesn't exist also returns `204 No Content`. The end result is the same either way (the game isn't there), which makes `DELETE` **idempotent**: sending it once or many times has the same effect.

#### Invalid input

Right now the API doesn't check the input. A `POST` without a required element, like `name`, still creates the game:

```http
POST http://localhost:5277/games
Content-Type: application/json

{ "genre": "Kids and Family", "price": 19.99, "releaseDate": "2011-11-18" }
```

```http
HTTP/1.1 201 Created
Location: http://localhost:5277/games/4

{ "id": 4, "name": null, "genre": "Kids and Family", "price": 19.99, "releaseDate": "2011-11-18" }
```

The API allowed an **invalid resource** to be created, with `null` as its name. Even though `Name` is a non-nullable `string` in `CreateGameDto`, the JSON deserializer doesn't enforce that, so a missing property just becomes `null`. The same applies to `PUT` with `UpdateGameDto`.

That's not correct. When the input is invalid, the API should reject it with **`400 Bad Request`** and a **validation error** that says what's wrong, and nothing should be created or changed.

#### Validating by hand

The first way to fix it is to check the input inside the endpoint:

```csharp
// POST /games
group.MapPost("/", (CreateGameDto newGame) =>
{
    if (string.IsNullOrEmpty(newGame.Name))
    {
        return Results.BadRequest("Name is required");
    }

    // ... create the game
});
```

- **`string.IsNullOrEmpty(...)`** is `true` when the name is `null` or `""`.
- **`Results.BadRequest("Name is required")`** returns **`400 Bad Request`** with the message, and the game isn't created.

This certainly works, but it quickly becomes challenging. There are many kinds of validation (required values, maximum lengths, ranges and more), and each one means more code, for **every property**, and again in the `PUT` endpoint. The endpoints fill up with checks.

#### Validating with data annotations

The easier way in .NET is to put the validation **into the DTOs**, using **data annotations**: attributes on the properties that describe the rules.

```csharp
using System.ComponentModel.DataAnnotations;

namespace GameStore.Api.Dtos;

public record class CreateGameDto(
    [Required][StringLength(50)] string Name,
    [Required][StringLength(20)] string Genre,
    [Range(1, 100)] decimal Price,
    DateOnly ReleaseDate
);
```

`UpdateGameDto` has the same annotations.

| Annotation | Rule |
| --- | --- |
| `[Required]` | The value must be present. For a `string`, `null` and `""` both fail. |
| `[StringLength(50)]` | The string can have at most 50 characters. |
| `[Range(1, 100)]` | The number must be between 1 and 100. |

Data annotations come from the **`System.ComponentModel.DataAnnotations`** namespace, which is built into .NET.

##### All built-in validation attributes

.NET 8 has about **20 built-in validation attributes**. All of them inherit from `ValidationAttribute`, and each accepts an `ErrorMessage` to replace the default message, like `[Required(ErrorMessage = "Give the game a name")]`.

**Presence and size**

| Attribute | Rule | Example |
| --- | --- | --- |
| `[Required]` | The value must be present. Strings can't be `null`, empty or only spaces (unless `AllowEmptyStrings = true`). | `[Required]` |
| `[StringLength(max)]` | String length at most `max`, optionally at least `MinimumLength` | `[StringLength(50, MinimumLength = 3)]` |
| `[MinLength(n)]` | String or collection has at least `n` characters/items | `[MinLength(3)]` |
| `[MaxLength(n)]` | String or collection has at most `n` characters/items | `[MaxLength(50)]` |
| `[Length(min, max)]` | String or collection length between `min` and `max` (new in .NET 8) | `[Length(3, 50)]` |

**Values**

| Attribute | Rule | Example |
| --- | --- | --- |
| `[Range(min, max)]` | Number (or date) between `min` and `max`, inclusive by default. .NET 8 adds `MinimumIsExclusive` / `MaximumIsExclusive`. | `[Range(1, 100)]` |
| `[AllowedValues(...)]` | Must be one of the listed values (new in .NET 8) | `[AllowedValues("Fighting", "Sports")]` |
| `[DeniedValues(...)]` | Must not be one of the listed values (new in .NET 8) | `[DeniedValues("Unknown")]` |
| `[EnumDataType(typeof(T))]` | Must be a valid value of the enum `T` | `[EnumDataType(typeof(Genre))]` |
| `[Compare("Other")]` | Must equal another property, like a password confirmation | `[Compare("Password")]` |

**Formats**

| Attribute | Rule | Example |
| --- | --- | --- |
| `[RegularExpression(pattern)]` | Must match the regex | `[RegularExpression(@"^[A-Z].*")]` |
| `[EmailAddress]` | Looks like an email address (a loose check: it mainly needs an `@`) | `[EmailAddress]` |
| `[Phone]` | Looks like a phone number | `[Phone]` |
| `[Url]` | Is an `http`, `https` or `ftp` URL | `[Url]` |
| `[CreditCard]` | Passes the credit card number checksum (Luhn) | `[CreditCard]` |
| `[FileExtensions(Extensions = ...)]` | A file name ends with one of the extensions | `[FileExtensions(Extensions = "png,jpg")]` |
| `[Base64String]` | Is valid Base64 text (new in .NET 8) | `[Base64String]` |
| `[DataType(DataType.X)]` | Mostly describes the kind of data (date, password, currency...) for UIs. It only validates a few types. | `[DataType(DataType.Date)]` |

**Custom rules**

| Option | Use |
| --- | --- |
| `[CustomValidation(typeof(T), "Method")]` | Calls a static method you write to validate the value |
| Your own attribute | Inherit from `ValidationAttribute` and override `IsValid` to make a reusable rule |
| `IValidatableObject` | Implement it on the DTO to validate several properties together (like "end date after start date") |

##### Attributes that don't validate

The same namespace (and `System.ComponentModel.DataAnnotations.Schema`) also has attributes that only **describe** data. They're used by UIs or by Entity Framework Core, not by validation:

- **Display:** `[Display]`, `[DisplayFormat]`, `[Editable]`, `[ScaffoldColumn]`, `[UIHint]`
- **Database mapping (EF Core):** `[Key]`, `[Timestamp]`, `[ConcurrencyCheck]`, `[Table]`, `[Column]`, `[NotMapped]`, `[ForeignKey]`, `[InverseProperty]`, `[DatabaseGenerated]`

##### Enforcing the validations: MinimalApis.Extensions

The annotations only **describe** the rules. Minimal APIs in .NET 8 don't check them on their own, so a little more is needed to **perform the validations automatically**. Instead of writing that code by hand, the project uses a NuGet package.

**NuGet** is the package manager for .NET. A **package** is a library someone else wrote and published, ready to add to a project. **[nuget.org](https://www.nuget.org)** is the public gallery of packages, with hundreds of thousands of them, so many common problems already have a tool that simplifies the work and avoids writing the code manually.

**[MinimalApis.Extensions](https://www.nuget.org/packages/MinimalApis.Extensions)** is a package of extra tools for Minimal APIs, created by Damian Edwards from the ASP.NET Core team. The one this project uses is **`WithParameterValidation()`**, which validates endpoint parameters against their data annotations.

The CLI command, with the version the course uses:

```bash
dotnet add package MinimalApis.Extensions --version 0.11.0
```

- **`dotnet add package`** downloads the package from nuget.org and adds it to the project in the current folder (run it in `GameStore.Api`).
- **`--version 0.11.0`** picks an exact version. Without it, the latest stable version is installed.
- It adds this line to `GameStore.Api.csproj`, which records the dependency:

  ```xml
  <PackageReference Include="MinimalApis.Extensions" Version="0.11.0" />
  ```

The package can also be added from VS Code: right-click the project in **Solution Explorer** and choose **Add NuGet Package**, or run **NuGet: Add NuGet Package** from the Command Palette.

Then **`.WithParameterValidation()`** turns validation on for the whole route group:

```csharp
var group = app.MapGroup("games")
               .WithParameterValidation();
```

Now, before an endpoint runs, its parameters are checked against their annotations. If any rule fails, the endpoint doesn't run, and the API returns **`400 Bad Request`** with every validation error:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": ["The Name field is required."]
  }
}
```

This is a **problem details** response (`Content-Type: application/problem+json`), the standard format for HTTP API errors. `errors` lists each invalid property with its messages, so the client knows exactly what to fix. The rules live in one place (the DTO), and the endpoints stay clean.

How it works: `WithParameterValidation()` adds an **endpoint filter** to every endpoint in the group. A filter is code that runs **before the handler**. This one checks every parameter that has data annotations (like `CreateGameDto newGame`). If everything is valid, the handler runs as usual. If not, the filter returns the `400` response itself and the handler is skipped.

> Newer versions of .NET (from .NET 10) can validate data annotations in Minimal APIs without a package. This project targets .NET 8, like the course, so it uses `MinimalApis.Extensions`.

#### The `Results` class

**`Results`** is a built-in ASP.NET Core class with many **pre-built responses**. Each method sets the right status code (and headers) for you, so there's no need to specify the status of the response manually:

| Method | Status | Use |
| --- | --- | --- |
| `Results.Ok(value)` | `200 OK` | Return data |
| `Results.Created(uri, value)` | `201 Created` | A resource was created, with the given `Location` |
| `Results.CreatedAtRoute(name, values, value)` | `201 Created` | A resource was created, with the `Location` built from a named route |
| `Results.NoContent()` | `204 No Content` | It worked, with nothing to return (like after `PUT` or `DELETE`) |
| `Results.BadRequest()` | `400 Bad Request` | The request is invalid |
| `Results.NotFound()` | `404 Not Found` | The resource doesn't exist |

The handler just returns C# objects (`List<GameDto>`). **ASP.NET Core takes care of transforming them into JSON**, which is called **serialization**:

- It uses the built-in **`System.Text.Json`** library, so no extra package is needed.
- Property names are converted to **camelCase** (`ReleaseDate` becomes `releaseDate`), the usual style for JSON.
- Types are written in standard formats, like `DateOnly` as `"1992-07-15"`.
- The response gets the `Content-Type: application/json` header.

It works the other way too: when a request has a JSON body, ASP.NET Core turns it into a C# object for the handler, which is called **deserialization**.

ASP.NET Core takes care of the rest: it reads route values and the JSON body into the handler's parameters, and turns the return value into the response (plain text for a `string`, JSON for an object like `GameDto`).

#### Minimal APIs vs controllers

The traditional alternative is **controllers** (ASP.NET Core MVC): classes that inherit from `ControllerBase`, with one method per endpoint and attributes like `[HttpGet]` and `[Route]`:

```csharp
[ApiController]
[Route("games")]
public class GamesController : ControllerBase
{
    [HttpGet("{id}")]
    public ActionResult<GameDto> GetGame(int id) { /* ... */ }
}
```

| | Minimal APIs | Controllers |
| --- | --- | --- |
| Where endpoints live | `Map...` calls on the app or a route group | Methods in controller classes |
| Routing | Route in the `Map...` call | `[Route]`, `[HttpGet]` and other attributes |
| Code needed | Very little | More structure and ceremony |
| Validation of data annotations | Needs a package in .NET 8 (`MinimalApis.Extensions`) | Built in with `[ApiController]` |
| Best for | APIs and microservices, small to large | Large apps already built on MVC, or teams used to it |

Both are fully supported by Microsoft. Minimal APIs are simpler, with less code and ceremony, so they're a good fit for APIs like this one. This course uses Minimal APIs.

Endpoints don't have to stay in `Program.cs`. As the API grows, they can be moved into their own file with **extension methods** and grouped with **route groups**.

### Moving endpoints out of Program.cs (extension methods)

With all the endpoints implemented, `Program.cs` had too much code. To keep it clean, the games endpoints, the in-memory list and the endpoint name constant moved to **`Endpoints/GamesEndpoints.cs`**:

```csharp
using GameStore.Api.Dtos;

namespace GameStore.Api.Endpoints;

public static class GamesEndpoints
{
    const string GetGameEndpointName = "GetGame";

    private static readonly List<GameDto> games = [ /* ... */ ];

    public static WebApplication MapGamesEndpoints(this WebApplication app)
    {
        // GET /games
        app.MapGet("games", () => games);

        // ... the other endpoints, unchanged

        return app;
    }
}
```

`Program.cs` now only has to call it:

```csharp
using GameStore.Api.Endpoints;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGamesEndpoints();

app.Run();
```

- **`MapGamesEndpoints` extends `WebApplication`**, so a single call in `Program.cs` maps all the endpoints the API needs for games.
- **`private static readonly List<GameDto> games`:** in `Program.cs` the list was a local variable. In a class it's a **field**, so it gets proper **modifiers**:

  | Modifier | Why |
  | --- | --- |
  | `private` | Only code inside `GamesEndpoints` can use the list. Other classes have to go through the endpoints. |
  | `static` | A static class can only have static members. Declaring the list as an instance member (without `static`) is a compile error: *CS0708: cannot declare instance members in a static class*. It also means there's **one list for the whole app**, shared by every request. |
  | `readonly` | The field can only be assigned where it's declared, so it can't be pointed to a different list later. The list's **contents** can still change (`Add`, `RemoveAll`, replacing items). |

  The constant `GetGameEndpointName` needs no extra modifiers: a `const` is static automatically, and class members without an access modifier are `private` by default.
- **`return app;`** returns the same `WebApplication`, so calls can be chained, like `app.MapGamesEndpoints().MapOtherEndpoints()`. (With the route group below, the method returns the group instead.)
- **`using GameStore.Api.Endpoints;`** in `Program.cs` makes the extension method visible.

#### Route groups

Every games endpoint repeats the same `games` prefix. ASP.NET Core can create a **route group** to define things the endpoints have in common, like that prefix, in one place:

```csharp
public static RouteGroupBuilder MapGamesEndpoints(this WebApplication app)
{
    var group = app.MapGroup("games");

    // GET /games
    group.MapGet("/", () => games);

    // GET /games/{id}
    group.MapGet("/{id}", (int id) => { /* ... */ })
    .WithName(GetGameEndpointName);

    // POST /games
    group.MapPost("/", (CreateGameDto newGame) => { /* ... */ });

    // PUT /games/{id}
    group.MapPut("/{id}", (int id, UpdateGameDto updatedGame) => { /* ... */ });

    // DELETE /games/{id}
    group.MapDelete("/{id}", (int id) => { /* ... */ });

    return group;
}
```

- **`app.MapGroup("games")`** returns a `RouteGroupBuilder`. Every endpoint mapped on the group gets the `games` prefix automatically.
- The endpoints aren't chained to each other: each one is mapped on the group separately (`group.MapGet(...)`, `group.MapPost(...)` and so on). Because they're mapped on `group` instead of `app`, each one gets the prefix. The only chaining is **`.WithName(...)`** on the `GET /games/{id}` endpoint, and it applies only to that endpoint.
- The endpoints now use routes **relative to the group**: `"/"` becomes `/games`, and `"/{id}"` becomes `/games/{id}`. The prefix is written once, so changing it only takes one edit.
- The method now returns the **`RouteGroupBuilder`** (`return group;`) instead of the `WebApplication`, so the caller could add more settings to the whole group.
- Besides the prefix, a group can apply other settings to all its endpoints at once, like validation filters or authorization.

#### What is an extension method?

An **extension method** adds a new method to an **existing type** without changing that type's code or creating a subclass. `WebApplication` is part of ASP.NET Core, so its code can't be edited, but an extension method can still add `MapGamesEndpoints` to it.

To write one:

1. Put it in a **`static` class** (`GamesEndpoints`).
2. Make the method **`static`**.
3. Put **`this`** before the first parameter. Its type is the type being extended: `this WebApplication app`.

Then it can be called as if it were one of that type's own methods:

```csharp
app.MapGamesEndpoints();                     // how it's called
GamesEndpoints.MapGamesEndpoints(app);       // what the compiler turns it into
```

The **`this`** keyword is what turns the method into an extension method. Without `this`, it's an ordinary static method, and it has to be called as `GamesEndpoints.MapGamesEndpoints(app)`. With `this`, it can be called as `app.MapGamesEndpoints()`.

The rules for writing an extension method:

- **The class must be `static`** (and non-generic, and not nested inside another class). Otherwise the compiler reports **`CS1106: Extension method must be defined in a non-generic static class`**.
- **The method must be `static`** too. A `static` class can only contain `static` members anyway.
- **The first parameter must have `this`**, and its type is the type being extended (`this WebApplication app`, `this CreateGameDto game`).
  - `this` extends the parameter's **type**, not one specific value: `this CreateGameDto game` adds `ToEntity()` to **every** `CreateGameDto`.
  - The parameter itself receives the **instance the method is called on**: in `newGame.ToEntity()`, `game` is `newGame`. It's the same as calling `GameMapping.ToEntity(newGame)`.

`static` on the class and the method is required, but it alone doesn't make an extension method: `this` does.

It's only "syntactic sugar": the method doesn't really become part of `WebApplication`, and it can only use what's public on `app`. The namespace with the extension method has to be imported (`using`) for it to show up.

Extension methods are everywhere in .NET. **`MapGet`, `MapPost`, `MapPut` and `MapDelete` are extension methods too**, defined by ASP.NET Core on `IEndpointRouteBuilder`, and LINQ methods like `Where` and `Select` are extension methods on collections.

## Database: Entity Framework Core

### Why a database

Until now, the games live in an **in-memory list**, so every change is lost when the app stops. The next step is to move away from that list and introduce a proper **database**, so the data is **persisted beyond the lifetime of the application**. Creating a game will store it in the database, and getting games will query the database.

The API uses **Entity Framework Core (EF Core)** for that.

### The problem: C# and SQL speak different languages

The API is written in **C#**, but a relational database server only understands **SQL** (Structured Query Language). They don't speak the same language. Without help, every operation would look like this:

```
 API request ──▶ C# code builds a SQL query ──▶ Database server runs it
                                                        │
 API response ◀── C# code turns the rows into objects ◀─┘
```

1. The C# code translates the API request into a carefully crafted **SQL query**.
2. It sends that query to the **database server**, which executes it.
3. The C# code reads back any resulting **rows** and translates them into the matching API response.

For example, `GET /games/1` would need something like:

```sql
SELECT Id, Name, Genre, Price, ReleaseDate
FROM Games
WHERE Id = 1;
```

and then code to copy each column of the row into a `GameDto`.

Doing all this by hand has several problems:

- **A new language to learn:** SQL, on top of C#.
- **A lot of data access code:** opening connections, building queries, reading rows, and more code to get good performance out of it.
- **Error-prone:** it's very easy to make mistakes when translating things from one side to the other, like a misspelled column name or a wrong type, and many of those only show up at run time.
- **Keeping things in sync by hand:** the C# models and the database tables must match. Every change to one has to be repeated manually in the other.

This is where **ORMs** make a big difference.

### What is an ORM?

**ORM** stands for **Object-Relational Mapping**. The two sides it connects are:

- An **object-oriented program**, like the C# API, which works with **objects** (classes, records, properties).
- A **relational database**, which stores data in **tables** (rows and columns).

Instead of writing custom code to map objects to tables every time data is sent to or received from the database, a **map** between them is set up once. The program keeps working with objects, while another component, the **object-relational mapper**, takes care of transforming objects into tables and back.

| C# (objects) | Database (tables) |
| --- | --- |
| Class | Table |
| Property | Column |
| Object (instance) | Row |

**Object-relational mapping** is a technique for converting data between a relational database and an object-oriented program.

### What is Entity Framework Core?

ASP.NET Core includes a great ORM framework: **Entity Framework Core (EF Core)**. It's a **lightweight, extensible, open source and cross-platform object-relational mapper for .NET**.

```
              C# code                     SQL statements
 REST API  ─────────────▶  EF Core  ─────────────────────▶  Database
           ◀─────────────           ◀─────────────────────
          Resulting objects              Resulting data
```

The API sends **C# code** to EF Core. EF Core turns it into **SQL statements** for the database, takes the **resulting data**, and gives the API back **resulting objects**. With EF Core, all the data access tasks are done in the familiar **C# language**.

Benefits:

- **No need to learn a new language:** queries are written in C#, and EF Core generates the SQL.
- **Minimal data access code (LINQ):** queries use **LINQ** (Language Integrated Query), like `dbContext.Games.Where(game => game.Price < 20)`, instead of hand-written SQL and row-reading code.
- **Tooling to keep C# models in sync with database tables:** **migrations** create and update the tables from the C# classes, so they don't have to be kept in sync by hand.
- **Change tracking:** EF Core tracks changes made to the objects it loaded, and saves only what changed when `SaveChanges` is called.
- **Multiple database providers:** the same C# models work with other relational databases, like SQLite, SQL Server, PostgreSQL or MySQL, by switching the **provider**. This course uses SQLite.

### The data model (entities)

To add database support with EF Core, the first step is to define the classes that represent the **data model** of the application. These classes are called **entities**, and each one maps to a database table.

Using the DTOs for this would be a bad idea. The DTOs represent the **contract between the API and its clients**, which should stay stable: clients depend on that exact shape of JSON. The data model, on the other hand, follows how the data is **stored**, and it changes as the database evolves (new columns, relationships between tables, and so on). Keeping them separate means the database can change without breaking clients, and the contract can stay the same.

| | DTOs (`Dtos/`) | Entities (`Entities/`) |
| --- | --- | --- |
| Represent | The contract with clients | The data model in the database |
| Type | Immutable records | Mutable classes |
| Used for | JSON sent to and from clients | Rows that EF Core reads and saves |
| Genre | A plain `string` | A `Genre` entity, linked through `GenreId` |

The endpoints convert between the two: a `CreateGameDto` becomes a `Game` entity before it's saved, and a `Game` entity becomes a `GameDto` before it's returned. This is called **mapping entities to DTOs**.

The entities live in the **`Entities`** folder.

`Entities/Genre.cs`:

```csharp
namespace GameStore.Api.Entities;

public class Genre
{
    public int Id { get; set; }

    public required string Name { get; set; }
}
```

`Entities/Game.cs`:

```csharp
namespace GameStore.Api.Entities;

public class Game
{
    public int Id { get; set; }

    public required string Name { get; set; }

    public int GenreId { get; set; }

    public Genre? Genre { get; set; }

    public decimal Price { get; set; }

    public DateOnly ReleaseDate { get; set; }
}
```

- **Classes instead of records:** entities are regular classes with `{ get; set; }` properties, because EF Core creates them, fills them from the database and **tracks changes** to their properties. They need to be mutable, unlike the immutable DTO records.
- **`Id`:** a property named `Id` becomes the table's **primary key** by convention. The database generates its value (auto-increment).
- **`required`:** `Name` must be set whenever a `Game` or `Genre` is created in code (`new Genre { Name = "Fighting" }`). Without it, `public string Name { get; set; }` shows a warning, because nullable reference types are enabled and nothing guarantees the property gets a value:

  > CS8618: Non-nullable property 'Name' must contain a non-null value when exiting constructor.

  There are three ways to fix it:

  | Option | Code | Effect |
  | --- | --- | --- |
  | Default value | `public string Name { get; set; } = string.Empty;` | Starts as `""`, so it's never `null`, but an object can be created without a real name |
  | Nullable | `public string? Name { get; set; }` | Allows `null`, so every use has to check for it |
  | **`required`** (used here) | `public required string Name { get; set; }` | The compiler forces a value whenever the object is created |

  `required` (C# 11) fits best: a game or genre without a name makes no sense, so the compiler makes sure one is always given.
- **Genre as its own entity:** in the DTOs, `Genre` is just a string. In the data model, it's a separate **`Genre` table**, so each genre is stored once and games refer to it. That's a **relationship** between the two tables, a **one-to-many** relationship: one genre can have many games, and each game has one genre. It avoids repeating the genre name in every game, and a genre's name only has to be changed in one place.
  - **`GenreId`:** the **foreign key**, the id of the game's genre. This is what's stored in the `Games` table.
  - **`Genre?`:** a **navigation property** to the related `Genre` object, so the code can use `game.Genre.Name`. It's nullable because, when getting a game from the database, the code **decides whether to load the genre too**. If it isn't loaded, `Genre` stays `null`, while `GenreId` still has the id.

  This **combination of two properties**, the foreign key (`GenreId`) and the navigation property (`Genre`), is how EF Core defines an association between two entities. It's not one-to-one: each game has one genre, but a genre can have many games.

| Entity | Table | Columns |
| --- | --- | --- |
| `Genre` | `Genres` | `Id`, `Name` |
| `Game` | `Games` | `Id`, `Name`, `GenreId` (foreign key to `Genres`), `Price`, `ReleaseDate` |

With `Game` and `Genre`, the two entities that represent the data model are defined.

### Adding EF Core with SQLite

To add proper EF Core support to the API, the project needs the EF Core package for the database it will use. This course uses **SQLite**.

**SQLite** is a **database engine** that's very simple and light. The whole database is a **single file** in the project, with no database server to install or run, which makes it great for learning and small apps. EF Core works with other databases too (SQL Server, PostgreSQL, MySQL and more), each through its own provider package, and the C# code stays mostly the same.

The package is **`Microsoft.EntityFrameworkCore.Sqlite`**, version **8.0.2** in this course (matching .NET 8). It includes **EF Core itself** plus the **SQLite provider**, the part that knows how to talk to SQLite.

CLI command (run in `GameStore.Api`):

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 8.0.2
```

It can also be installed from **nuget.org** through VS Code: right-click the project in **Solution Explorer**, choose **Add NuGet Package**, search for `Microsoft.EntityFrameworkCore.Sqlite` and pick version `8.0.2`.

It adds this line to `GameStore.Api.csproj`:

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="8.0.2" />
```

### The DbContext (GameStoreContext)

The **`DbContext`** is the main class for working with the database in EF Core. It represents a **session with the database**: through it, the code queries data, adds, updates and deletes entities, and saves the changes. It also holds the **map** between the entities and the tables.

It's the **intermediary** between the C# code and the database: the code works with entity objects, and the `DbContext` turns that into database operations.

For anyone familiar with the **repository** or **unit of work** patterns, the `DbContext` is a **combination of both**:

| Pattern | What it is | In EF Core |
| --- | --- | --- |
| **Repository** | An object that acts like a collection of entities, hiding how they're stored. Code adds, finds and removes items without writing SQL. | Each **`DbSet`** (`Games`, `Genres`) works as a repository for its entity |
| **Unit of work** | Keeps track of every change made during a business operation, then saves them all together as **one transaction** (all succeed or none do) | The **`DbContext`** tracks the changes to its entities, and **`SaveChanges()`** writes them all to the database in one transaction |

So there's usually no need to write separate repository or unit of work classes on top of EF Core.

The project's context is **`GameStoreContext`**, in the **`Data`** folder (`Data/GameStoreContext.cs`):

```csharp
using GameStore.Api.Entities;
using Microsoft.EntityFrameworkCore;

namespace GameStore.Api.Data;

public class GameStoreContext(DbContextOptions<GameStoreContext> options)
    : DbContext(options)
{
    public DbSet<Game> Games => Set<Game>();

    public DbSet<Genre> Genres => Set<Genre>();
}
```

- **`: DbContext(options)`:** `GameStoreContext` inherits from EF Core's `DbContext`, which provides all the database functionality.
- **`(DbContextOptions<GameStoreContext> options)`:** a **primary constructor** (C# 12), with the parameter declared right after the class name. The options say **which database to use and how to connect** (here, SQLite and its connection string). They're passed to the base `DbContext` and provided by ASP.NET Core when the context is registered.

  `GameStoreContext` **receives** the options and **sends** them to the **base `DbContext` constructor** (`: DbContext(options)`). That's how the context gets all the details about how to connect to the actual database. The primary constructor is a shorter way to write this classic constructor:

  ```csharp
  public class GameStoreContext : DbContext
  {
      public GameStoreContext(DbContextOptions<GameStoreContext> options)
          : base(options)
      {
      }
  }
  ```
- **`DbSet<Game> Games`:** the context needs a representation of the objects to map into the database, here **games** and **genres**. That's a **`DbSet`** with the type of the entity (`DbSet<Game>`, `DbSet<Genre>`). It represents a **table**: `Games` maps to the `Games` table and `Genres` to the `Genres` table.

  A `DbSet` is used to **query and save** instances of that entity, like `Game`. Any **LINQ query** against a `DbSet<Game>` is **translated into a database query**:

  ```csharp
  var cheapGames = dbContext.Games
      .Where(game => game.Price < 20)
      .OrderBy(game => game.Name)
      .ToList();
  ```

  EF Core turns that into SQL like:

  ```sql
  SELECT Id, Name, GenreId, Price, ReleaseDate
  FROM Games
  WHERE Price < 20
  ORDER BY Name;
  ```

  Saving works the same way: `dbContext.Games.Add(game)` followed by `dbContext.SaveChanges()` becomes an `INSERT`.
- **`=> Set<Game>()`:** an expression-bodied property that returns the `DbSet` EF Core manages for that entity.

### Registering the DbContext

With `GameStoreContext` ready to map the entities into a database, the app needs to know **how to connect to the SQLite database** through it. That's done by **registering the context** at startup, in `Program.cs`, using the `builder` object to **register services**:

```csharp
using GameStore.Api.Data;
using GameStore.Api.Endpoints;

var builder = WebApplication.CreateBuilder(args);

var connString = "Data Source=GameStore.db";
builder.Services.AddSqlite<GameStoreContext>(connString);

var app = builder.Build();

app.MapGamesEndpoints();

app.Run();
```

- **`builder.Services`** is the app's **service collection**: the list of services (objects) the app can provide to the code that needs them. This is **dependency injection**, which the course covers in more detail.
- **`AddSqlite<GameStoreContext>(connString)`** registers `GameStoreContext` as a service and configures it to use **SQLite** with the given connection string. This is where the `DbContextOptions` the context receives come from.
- **The connection string** `"Data Source=GameStore.db"` tells SQLite which file holds the database: `GameStore.db`, in the folder the app runs from. SQLite creates the file if it doesn't exist.
- Services must be registered **before** `builder.Build()`. After that, the list of services is fixed.

**How `AddSqlite` uses dependency injection.** `AddSqlite` takes advantage of a mechanism called **dependency injection (DI)**. Because the context was added to the services in `Program.cs`, the code that needs a `GameStoreContext` never creates one itself. Instead, whenever one is needed:

1. EF Core reads the **connection string** given to `AddSqlite`.
2. It builds the **`DbContextOptions<GameStoreContext>`**, which contain all the details from that connection string (SQLite as the provider, and the `GameStore.db` file).
3. It **creates an instance** of `GameStoreContext` and **passes in** those options through its constructor.

With those options, the context can **connect to the database** and **map the entities to tables**.

**Why the connection string shouldn't stay in the code.** Right now the connection string is **hard-coded** in `Program.cs`. This one is simple and has no secrets or credentials, but having it in the code isn't ideal:

- Changing it (for another environment, like production) means changing the code and rebuilding the app.
- Real connection strings often include credentials, like a user and password, which must never be committed.

So it should live **outside the codebase**. Where to put it is answered by the **ASP.NET Core configuration system**.

### The ASP.NET Core configuration system

ASP.NET Core reads configuration from **many sources** and combines them into one object, **`IConfiguration`**. The app reads values from `IConfiguration` without caring which source they came from:

```
   appsettings.json ─┐
 Command line args ──┤
Environment variables┼──▶  IConfiguration  ──▶  REST API  ──▶  Database
      User secrets ──┤      (connection           (connection
     Cloud sources ──┘       string)               string)
```

| Source | Use |
| --- | --- |
| `appsettings.json` | Settings that aren't secret. **Never store credentials here**: it's committed with the code. |
| Command-line arguments | Values passed when starting the app, like `dotnet run --ConnectionStrings:GameStore="..."` |
| Environment variables | Values set on the machine or container, common in production |
| **User secrets** | **Use this if the connection string includes secrets** during development. They're stored on your machine, outside the project folder, so they're never committed. |
| **Cloud sources** | Secret stores in the cloud for production, like **Azure Key Vault**, AWS Secrets Manager or Google Secret Manager |

If the same key is in several sources, the one loaded **later wins** (see the order in the **Configuration (appsettings.json)** section).

### Reading the connection string from appsettings.json

The connection string has no secrets, so it moved to **`appsettings.json`**, in a **`ConnectionStrings`** section:

```json
{
  "Logging": { ... },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "GameStore": "Data Source=GameStore.db"
  }
}
```

`Program.cs` now reads it from configuration instead of hard-coding it:

```csharp
var connString = builder.Configuration.GetConnectionString("GameStore");
builder.Services.AddSqlite<GameStoreContext>(connString);
```

- **`builder.Configuration`** gives access to the app's configuration object. Its type is `ConfigurationManager`, which implements **`IConfiguration`**. It collects the configuration from **every source configured for the app** (`appsettings.json`, `appsettings.{Environment}.json`, user secrets, environment variables and command-line arguments), already loaded by `WebApplication.CreateBuilder(args)`. Reading a value gets it from whichever source wins.
- **`ConnectionStrings`** is a **section** of `appsettings.json` (a JSON object), and **`GameStore`** is a **key** inside it, with the connection string as its **value**. A section can hold several keys, like one connection string per database.
- Configuration joins nested keys with a **colon** (`:`), so the full key is **`ConnectionStrings:GameStore`**. It could also be read as `builder.Configuration["ConnectionStrings:GameStore"]`.
- **`GetConnectionString("GameStore")`** is a shortcut for reading `ConnectionStrings:GameStore`: it looks for the key inside the `ConnectionStrings` section.

The connection string can now change per environment (with `appsettings.Development.json`, an environment variable or user secrets) without touching the code.

**Where the database file goes.** `Data Source=GameStore.db` is a **relative path**, so the file is created in the app's working directory. When the app runs with `dotnet run` (or `F5`) from the project folder, and when the EF Core tools run there, that's the **root of the project**: `GameStore.Api/GameStore.db`. That's why the connection string is just the file name.

### Creating the database with migrations

At this point the app is ready to talk to the database, but the database itself has to be created. That's done with **migrations**: the EF Core process that takes the entities that make up the data model and turns them into the **corresponding tables** in the database, properly mapped to those objects. A migration is C# code, generated from the entities and the `DbContext`, that creates or changes the database schema (tables, columns, keys). Migrations are the tooling that keeps the C# models and the database tables in sync.

**1. The tools.** Migrations are created with the **`dotnet-ef`** tool (the EF Core CLI tools), which runs all sorts of EF Core tasks against the app: creating and removing migrations, updating the database, inspecting the `DbContext` and more. It's a **.NET tool** from NuGet. **`--global`** installs it for the whole machine, so the `dotnet ef` command can be used from **any .NET project** on this machine, not only this one. It's installed at the version the course uses:

```bash
dotnet tool install --global dotnet-ef --version 8.0.2
```

If another version is already installed, change it with `dotnet tool update --global dotnet-ef --version 8.0.2` (add `--allow-downgrade` when going to an older version). `dotnet ef --version` shows the installed version.

The tool also needs the **`Microsoft.EntityFrameworkCore.Design`** package in the project, at the same version as EF Core. It has the code the tool uses to **create and manage migrations** for this specific project (run in `GameStore.Api`):

```bash
dotnet add package Microsoft.EntityFrameworkCore.Design --version 8.0.2
```

It's added with `<PrivateAssets>all</PrivateAssets>`, which means it's only used at **design time** by the tools, not shipped with the app.

**2. Create the migration** (run in `GameStore.Api`):

```bash
dotnet ef migrations add InitialCreate --output-dir Data/Migrations
```

- Run it in the **`GameStore.Api` directory**, where the project file is.
- **`InitialCreate`** is the migration's name. **Any name works**, but a descriptive one helps later, like `AddGameDescription` for a migration that adds a column. `InitialCreate` is the usual name for the first migration.
- **`--output-dir Data/Migrations`** puts the files in `Data/Migrations`, next to the `DbContext`. Without it, they go to a `Migrations` folder in the project root.
- On Windows the path is often written with a backslash (`Data\Migrations`). On macOS and Linux it must be a forward slash (`Data/Migrations`), which also works on Windows.

It generates three files in `Data/Migrations`:

| File | What it holds |
| --- | --- |
| `<timestamp>_InitialCreate.cs` | **`Up()`** creates the `Genres` and `Games` tables, the foreign key and an index. **`Down()`** drops them, to undo the migration. |
| `<timestamp>_InitialCreate.Designer.cs` | Metadata about the model at the time of this migration |
| `GameStoreContextModelSnapshot.cs` | A snapshot of the current model, used to work out what changed for the next migration |

**`Up` and `Down`.** Every migration class has two methods:

- **`Up()`** moves the database **forward**: it applies the changes of this migration. When the database is missing migrations, EF Core runs their `Up()` methods in order until the database is up to date. For `InitialCreate`, `Up()` creates the `Genres` and `Games` tables.
- **`Down()`** moves the database **back** to the state it was in before this migration, undoing what `Up()` did. For `InitialCreate`, `Down()` drops the `Games` and `Genres` tables.

```csharp
public partial class InitialCreate : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(name: "Genres", /* ... */);
        migrationBuilder.CreateTable(name: "Games", /* ... */);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(name: "Games");
        migrationBuilder.DropTable(name: "Genres");
    }
}
```

`Down()` runs when the database is updated to an **earlier** migration: `dotnet ef database update <MigrationName>` goes back to that migration, and `dotnet ef database update 0` undoes every migration.

**3. Apply the migration** to create the database:

```bash
dotnet ef database update
```

That creates `GameStore.db` with three tables:

- **`Genres`:** `Id` (primary key, auto-increment) and `Name`
- **`Games`:** `Id` (primary key, auto-increment), `Name`, `GenreId` (foreign key to `Genres.Id`), `Price` and `ReleaseDate`
- **`__EFMigrationsHistory`:** EF Core's record of **every migration executed against the database**. Each applied migration gets a row:

  | MigrationId | ProductVersion |
  | --- | --- |
  | `20261201183343_InitialCreate` | `8.0.2` |

  `ProductVersion` is the EF Core version that applied it. `dotnet ef database update` compares this table with the migrations in the project, and only runs `Up()` for the ones missing here. Going back to an earlier migration runs `Down()` and removes the rows of the undone migrations.

**The foreign key.** The migration creates a **foreign key** (`FK_Games_Genres_GenreId`) that relates the `GenreId` column of the `Games` table to the `Id` column of the `Genres` table:

```sql
CONSTRAINT "FK_Games_Genres_GenreId" FOREIGN KEY ("GenreId")
    REFERENCES "Genres" ("Id") ON DELETE CASCADE
```

- **Every `GenreId` used in `Games` has to exist in `Genres`.** The database rejects a game whose `GenreId` points to a genre that doesn't exist. This is called **referential integrity**: no game can point to a missing genre.
- **`ON DELETE CASCADE`:** deleting a genre also deletes all its games, so no game is left pointing to it. EF Core chose this because `GenreId` is a non-nullable `int`, so a game must always have a genre.
- **`IX_Games_GenreId`:** an **index** on the foreign key column, which makes looking up the games of a genre faster.

SQLite only enforces foreign keys when they're turned on for the connection, and EF Core's SQLite provider turns them on automatically.

SQLite has few column types, so `decimal` and `DateOnly` are stored as `TEXT`, and EF Core converts them back when reading.

**Where the database was created.** `GameStore.db` was created in the **project root** (`GameStore.Api/`) because the connection string (`Data Source=GameStore.db`) points there. A different location is just a different connection string, set before running the migration, like `Data Source=Data/GameStore.db` (the folder has to exist). The project root is fine here, since this is a **local development** database.

**The migrations are committed, but the database file isn't.** `.gitignore` excludes the database files, so this local database never gets checked in to git:

```gitignore
# SQLite database files (created by EF Core migrations)
*.db
*.db-shm
*.db-wal
```

Anyone can recreate the database from the migrations with `dotnet ef database update`.

**The `-shm` and `-wal` files.** Next to `GameStore.db`, SQLite also creates `GameStore.db-shm` and `GameStore.db-wal`. They're part of SQLite's **WAL (write-ahead logging)** mode, which EF Core turns on for new SQLite databases:

| File | What it holds |
| --- | --- |
| `GameStore.db` | The database itself |
| `GameStore.db-wal` | The **write-ahead log**: recent changes are written here first and later moved (**checkpointed**) into `GameStore.db` |
| `GameStore.db-shm` | **Shared memory**: an index into the WAL file, so several connections can read and write at the same time |

They're **needed while the database is in use**. SQLite creates and manages them automatically, so there's nothing to do with them by hand. Don't delete them while the app is running: the `-wal` file can hold changes that aren't in `GameStore.db` yet. When every connection closes, SQLite moves the changes into `GameStore.db`, and the extra files become empty or disappear. They're temporary, so they're excluded from git too.

### Applying migrations automatically on startup

To simplify things, a bit of code at **startup** applies any **missing migrations** when the app starts. That way there's no need to run `dotnet ef database update` every time a new migration is added: starting the app is enough.

`Data/DataExtensions.cs`:

```csharp
using Microsoft.EntityFrameworkCore;

namespace GameStore.Api.Data;

public static class DataExtensions
{
    public static void MigrateDb(this WebApplication app)
    {
        using var scope = app.Services.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<GameStoreContext>();
        dbContext.Database.Migrate();
    }
}
```

`Program.cs` calls it after mapping the endpoints, before running the app:

```csharp
app.MapGamesEndpoints();

app.MigrateDb();

app.Run();
```

- **`MigrateDb`** is an **extension method** on `WebApplication`, like `MapGamesEndpoints`, so `Program.cs` stays clean.
- **`app.Services.CreateScope()`** creates a **scope**: a short-lived container for services. Everything that has to do with the database uses a **scoped lifetime**: `AddSqlite` registers `GameStoreContext` as a **scoped** service, so there's one instance per scope (normally one per HTTP request). That's why the context **can't be taken directly** from `app.Services`. In Development, ASP.NET Core even throws an error for that: *Cannot resolve scoped service 'GameStoreContext' from root provider*. At startup there's no request, so a scope is provisioned by hand, and then the code can start interacting with the database. **`using var`** disposes the scope, and the context with it, when the method ends. Dependency injection and service lifetimes are covered in more detail later.
- **`GetRequiredService<GameStoreContext>()`** uses the scope to ask ASP.NET Core's **service container** for an instance of a registered service, here the context. This works because of the `AddSqlite` line in `Program.cs`: it **registers** `GameStoreContext` in the service container, so ASP.NET Core **knows about the type** and is ready to **provide an instance** whenever one is requested. The instance is created with the options from `AddSqlite`. `GetRequiredService` throws if the service isn't registered.

  | Step | Where | What happens |
  | --- | --- | --- |
  | **Register** | `builder.Services.AddSqlite<GameStoreContext>(...)` in `Program.cs` | The service container learns about the type and how to create it |
  | **Request** | `scope.ServiceProvider.GetRequiredService<GameStoreContext>()` | The container creates (or reuses, within the scope) an instance and hands it over |
- **`dbContext.Database`** gives access to the **database itself** (a `DatabaseFacade`), for database-level operations rather than working with entities: applying migrations, creating or deleting the database, transactions, running raw SQL. From there, **`Migrate()`** does the same as `dotnet ef database update`: it compares `__EFMigrationsHistory` with the migrations in the project, and applies the missing ones. If the database file doesn't exist, it creates it.

Creating new migrations still needs `dotnet ef migrations add <Name>`. Only **applying** them is now automatic.

### Seeding genres (data seeding)

Games belong to a **genre** (a game category), and the genres have to exist in the `Genres` table before any game can use them (because of the foreign key). They're populated with a very simple **data seeding** process, set up directly in `GameStoreContext`:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Genre>().HasData(
        new { Id = 1, Name = "Fighting" },
        new { Id = 2, Name = "Roleplaying" },
        new { Id = 3, Name = "Sports" },
        new { Id = 4, Name = "Racing" },
        new { Id = 5, Name = "Kids and Family" }
    );
}
```

- **`OnModelCreating`** is a `DbContext` method EF Core calls while building the **model** (the map between the entities and the tables). That happens the first time the context is used, including when migrations are created or applied. Overriding it allows extra configuration with the **`ModelBuilder`**.

  When the override is created in the editor (type `override` and pick `OnModelCreating`), it starts like this:

  ```csharp
  protected override void OnModelCreating(ModelBuilder modelBuilder)
  {
      base.OnModelCreating(modelBuilder);
  }
  ```

  `base.OnModelCreating(modelBuilder)` calls the original method in `DbContext`. That method has nothing to configure, so the call is replaced with the seeding code.
- **Very static data:** `HasData` is meant for **static data** that rarely changes, like the list of genres. Data that users create and change all the time, like games, goes through the API instead.

`OnModelCreating` is an opportunity to **slightly modify the model** to the app's needs. Besides seed data, it's where the **Fluent API** configures things the conventions don't cover, like `modelBuilder.Entity<Game>().Property(game => game.Name).HasMaxLength(50)`.

Seeding with `HasData` is only for **very simple** data, like a short list of categories. It doesn't fit data that needs **more complex operations**:

- Every row needs a **fixed id**, and related data has to be linked by id by hand.
- Any change to the data means a **new migration**.
- It can't run logic, like reading files, calling services or creating different data per environment.

For that kind of data, the usual approach is custom seeding code that runs at startup (for example next to `MigrateDb`), using the `DbContext` like any other code.
- **`modelBuilder.Entity<Genre>().HasData(...)`** declares **seed data**: rows the `Genres` table must contain.
- **Anonymous objects** (`new { Id = 1, Name = "Fighting" }`) are used instead of `new Genre { ... }`. They only need the values to insert.
- **The `Id` has to be set explicitly.** Seed data is compared between migrations by its primary key, so EF Core needs a fixed id to know whether each row was added, changed or removed.

Seed data becomes part of the model, so it's added to the database with a **migration**:

```bash
dotnet ef migrations add SeedGenres --output-dir Data/Migrations
```

Its `Up()` inserts the five genres (and its `Down()` deletes them). EF Core turns it into:

```sql
INSERT INTO "Genres" ("Id", "Name") VALUES (1, 'Fighting');
INSERT INTO "Genres" ("Id", "Name") VALUES (2, 'Roleplaying');
-- ...
```

No `dotnet ef database update` is needed: `MigrateDb` applies the migration **when the app starts**, so the genres are populated on startup. Changing the seed data later (adding a genre, renaming one) means adding another migration.

### Looking into the database (SQLite extension)

The **SQLite** VS Code extension (alexcvzz) gives access to the database right from VS Code:

1. In the Explorer, **right-click `GameStore.db`** and choose **Open Database**.
2. A **SQLITE EXPLORER** section appears at the bottom of the Explorer sidebar, with the database inside.
3. Expand it to see the tables (`Games`, `Genres`, `__EFMigrationsHistory`), and expand a table to see its columns and types.

> The **SQLITE EXPLORER** section **doesn't stay open** between sessions. It only shows up after **Open Database**, and it's gone again after closing or reloading VS Code (or after **Close Database**). To bring it back, right-click `GameStore.db` and choose **Open Database** again, or run **SQLite: Open Database** from the Command Palette (`Cmd+Shift+P`).

From there you can start looking into the database:

- **See a table's data:** right-click a table and choose **Show Table**. The rows open in a new tab.
- **Run SQL:** right-click the database and choose **New Query**, write a query like `SELECT * FROM Games;`, then right-click in the editor and choose **Run Query**.

Right after the migration the tables exist but are empty. They fill up once the API saves games and genres to the database.

## Dependency injection (DI)

Before the endpoints can start using the `GameStoreContext`, it's important to understand **dependency injection**, since that's how the context gets to them. `Program.cs` already uses it to register the context:

```csharp
builder.Services.AddSqlite<GameStoreContext>(connString);
```

### What is a dependency?

Take two classes: **`MyService`** and **`MyLogger`**. `MyService` calls the **`LogThis`** method of `MyLogger` to log messages to a file whenever it performs an important operation.

```
 MyService ── LogThis("foo") ──▶ MyLogger
                                 (dependency)
```

Since `MyService` uses functionality of `MyLogger`, like `LogThis`, **`MyLogger` is a dependency of `MyService`**. A **dependency** is an object that another object needs to do its job. In GameStore, for example, the code that saves games depends on `GameStoreContext`.

### The problem: creating dependencies yourself

To start using `MyLogger`, `MyService` creates an instance of it in its constructor, and then it can call `LogThis`:

```csharp
public MyService()
{
    var logger = new MyLogger();
    logger.LogThis("I'm Ready!");
}
```

At first glance this doesn't look like a problem. But suppose the author of `MyLogger` slightly modifies it, so that its constructor now needs a **`MyFileWritter`** object, because that's where the output file is defined. `MyService` has to change too:

```csharp
public MyService()
{
    var writter = new MyFileWritter("output.log");
    var logger = new MyLogger(writter);
    logger.LogThis("I'm Ready!");
}
```

The change looks simple, but it reveals a few important problems:

- **Tight coupling:** `MyService` is tightly coupled to the `MyLogger` dependency. Any change to `MyLogger` requires changes to `MyService`.
- **It has to know how to build the dependency:** `MyService` needs to know how to construct and configure `MyLogger`. `MyFileWritter` is only needed by `MyLogger`, yet `MyService` has to create it and configure it with the right file for the output logs.
- **Hard to test:** the `MyLogger` dependency can't be **mocked** or **stubbed** (replaced with a fake version for tests). Every test of `MyService` would create the real `output.log` file, which slows tests down, and that's assuming the tests even have a place where they can write files.

The same would happen with `GameStoreContext`: a class creating it with `new` would need the `DbContextOptions`, which means knowing the connection string and the database provider.

Fortunately, there's a better way to do this: **dependency injection**.

### The solution: receive dependencies instead

With dependency injection, the class **doesn't create** its dependencies. It **declares** what it needs, usually as constructor parameters, and **receives** them from outside:

```csharp
public MyService(MyLogger logger)
{
    logger.LogThis("I'm Ready!");
}
```

This time `MyService` still uses `LogThis`, but `MyLogger` is **not explicitly constructed** by `MyService`. Instead, `MyLogger` is **passed in as a constructor parameter**: it's **injected** into the `MyService` constructor. `MyService` doesn't need to know how to construct or configure the logger. It just receives it and can start using it right away.

Someone else creates the `MyLogger` (and the `MyFileWritter` it needs) and **injects** it. If `MyLogger`'s constructor changes again, `MyService` doesn't change at all. The same goes for `GameStoreContext`: a class that needs it just receives one. This idea of handing control over object creation to someone else is called **inversion of control (IoC)**.

### The service container

But if `MyService` doesn't construct the logger, who does? ASP.NET Core provides **`IServiceProvider`**, known as the **service container** (also called the DI container or IoC container):

```
 MyLogger ──────────── Register ──┐
                                  ▼
 Another dependency ── Register ─▶ Service container (IServiceProvider)
                                  │ resolve, construct and inject dependencies
                                  ▼
 HTTP request ──────────────────▶ MyService
```

1. During **startup**, typically in `Program.cs`, the app **registers** `MyLogger` and any other dependencies with the service container.
2. Later, when a new **HTTP request** arrives and the app needs an instance of `MyService`, the service container notices its **dependencies**, then **resolves, constructs and injects** them into a new instance of `MyService` through its constructor.

It works in two steps:

| Step | When | Code | What happens |
| --- | --- | --- | --- |
| **1. Register** | At startup, before `builder.Build()` | `builder.Services.AddSqlite<GameStoreContext>(connString)` | The container learns about the type, how to create it, and its **lifetime** |
| **2. Resolve** | Whenever an instance is needed | A parameter of an endpoint, a constructor, or `GetRequiredService<T>()` | The container creates the instance (with all of its own dependencies) or reuses an existing one, and hands it over |

So **registering** `GameStoreContext` means: ASP.NET Core now **knows about the type** and is **ready to provide an instance** of it whenever one is requested. Because the registration says "SQLite, with this connection string", the container also knows how to build the `DbContextOptions` that the context needs. The code that uses the context never deals with any of that.

`builder.Services` is the **`IServiceCollection`** where registrations are made. `builder.Build()` turns it into the service provider (`app.Services`), and after that, no more services can be registered.

### How endpoints receive services

Minimal API handlers receive services as **parameters**. ASP.NET Core sees that a parameter's type is a registered service and **injects** an instance:

```csharp
group.MapGet("/", (GameStoreContext dbContext) => /* use dbContext */);
```

No `new`, no connection string: the endpoint just asks for a `GameStoreContext`. Classes receive services through their **constructor** in the same way.

### Benefits

- **`MyService` isn't affected by changes to its dependencies.** No matter how many times the constructor of `MyLogger` changes, `MyService` doesn't need to change, because it never creates `MyLogger` instances.
- **`MyService` doesn't need to know how to construct or configure its dependencies.**
- **Dependencies can also be injected as parameters to Minimal API endpoints**, not only into constructors.
- **It opens the door to using dependency inversion** (see below).
- **Loose coupling:** classes depend on what they need, not on how it's built.
- **One place to configure:** how a service is created is defined once, at registration. Changing it (like switching from SQLite to another database) only touches `Program.cs`.
- **Testability:** tests can register or pass fake implementations.
- **Managed lifetimes:** the container decides when to create, share and dispose instances, following each service's **lifetime** (transient, scoped or singleton). `GameStoreContext` is **scoped**, which is why `MigrateDb` creates a scope to get one.

### Dependency inversion

The **dependency inversion principle** (the **D** in the **SOLID** principles) states:

> Code should depend on **abstractions** as opposed to **concrete implementations**.

#### The problem

Right now `MyService` depends directly on the concrete `MyLogger` class, which writes logs to an output file. Say the app moves to the cloud and logs now need to go to a cloud service, through a new `CloudLogger` class.

One option is to modify `MyService` so it receives and uses a `CloudLogger` instead of a `MyLogger`. But then `MyService` has to change every time the logger changes.

#### The solution

Instead, `MyService` depends on a new **`ILogger` interface** that provides all the logging functionality it needs. Then both `MyLogger` and `CloudLogger` **implement** that interface:

```
                 MyService ──X──> MyLogger
                     │                │
                 depends on       implements
                     ▼                ▼
ConsoleLogger ──> ILogger <──────────────── CloudLogger
                     ▲
                 DBLogger
   (ConsoleLogger and DBLogger also implement ILogger)
```

- `MyService` is now **decoupled** from the logger dependency.
- It can use `MyLogger`, `CloudLogger`, or any future logger (`ConsoleLogger`, `DBLogger`, ...) **without ever being modified**.
- The only thing a logger needs to do is **implement the interface** `MyService` depends on.

```csharp
public interface ILogger
{
    void LogThis(string message);
}

public class MyLogger(MyFileWritter writter) : ILogger
{
    public void LogThis(string message) { /* write to the output file */ }
}

public class CloudLogger : ILogger
{
    public void LogThis(string message) { /* send to the cloud service */ }
}
```

This is how the logger is now injected into `MyService`. It receives an `ILogger`, not a specific class:

```csharp
public MyService(ILogger logger)
{
    logger.LogThis("I'm Ready!");
}
```

The registration in `Program.cs` decides **which implementation** is used for the interface. Switching loggers only changes this line:

```csharp
builder.Services.AddSingleton<ILogger, CloudLogger>();
```

> `ILogger` here is the name of the example interface. ASP.NET Core also has its own built-in `ILogger` (in `Microsoft.Extensions.Logging`), which is a separate thing.

#### Benefits

- **The logger dependency can be swapped** for a different implementation **without modifying `MyService`**.
- **It's easier to test `MyService`**, since the logger dependency can be **mocked or stubbed** (replaced with a fake that, for example, writes nothing).
- **The code is cleaner, easier to modify and easier to reuse.**

DI makes this possible: since `MyService` never creates its dependencies, it doesn't need to know their concrete class, only the interface. That's why DI "opens the door" to dependency inversion.

## Service lifetimes

With DI, the app **registers** its dependencies on startup (like `MyLogger`). Later, when an HTTP request arrives, `IServiceProvider` **resolves, constructs and injects** an instance of `MyLogger` into a new instance of the class that needs it (`MyService`).

That leaves some questions open:

- When a **new request** comes in, should `IServiceProvider` create a **brand new** `MyLogger` instance, or **reuse** the same one?
- If **another service** that also depends on `MyLogger` has to be created for a request, does it get the **same** `MyLogger` instance or a **new** one?

```
                     ┌─ Your Web App ─────────────┐                              MyLogger
HTTP Request ──────▶ │ MyService                  │                                 │
HTTP Request ──────▶ │ (uses MyLogger)            │   Resolve, construct, inject    Register
                     │                            │ ◀── MyLogger ◀── IServiceProvider ◀┘
                     │ AnotherService             │                    │
                     │ (uses MyLogger)            │          ┌─────────┴──────────┐
                     └────────────────────────────┘    Create new          Reuse same
                                                       MyLogger instance?  MyLogger instance?
```

The answer is the **service lifetime**, which is configured when the service is **registered** with the service container. The lifetime decides **when** an instance is created and **how long** it's reused.

There are **three** service lifetimes:

- **Transient**
- **Scoped**
- **Singleton**

### Transient

Say `MyLogger` is a **very lightweight, stateless** service, so it's fine to create a new instance **every single time** any class needs it. In that case, register it with **`AddTransient`**:

```csharp
builder.Services.AddTransient<MyLogger>();
```

- When the **first HTTP request** arrives, `IServiceProvider` resolves, constructs and injects a **new** `MyLogger` instance into `MyService`.
- When a **second HTTP request** arrives, `IServiceProvider` constructs and injects a **brand new** `MyLogger` instance, which has **nothing to do with the first one**.
- If **any other service** in those requests (like `AnotherService`) also depends on `MyLogger`, it **also gets a brand new instance**, even within the same request.

```
                     ┌─ Your Web App ──────┐                             MyLogger
HTTP Request ──────▶ │ MyService           │ ◀── MyLogger (1) ◀─┐            │
HTTP Request ──────▶ │ (uses MyLogger)     │ ◀── MyLogger (2) ◀─┤   AddTransient<MyLogger>()
                     │                     │                    │            │
                     │ AnotherService      │                    ├── IServiceProvider ◀┘
                     │ (uses MyLogger)     │ ◀── MyLogger (3) ◀─┘
                     └─────────────────────┘
            (1), (2) and (3) are three different instances
```

> **Transient lifetime services are created each time they are requested from the service container (`IServiceProvider`).**

### Scoped

Say `MyLogger` keeps track of some **state** that needs to be **shared across multiple classes** taking part in the **same HTTP request**. In that case, register it with **`AddScoped`**:

```csharp
builder.Services.AddScoped<MyLogger>();
```

- When an **HTTP request** arrives, `IServiceProvider` resolves, constructs and injects a **new** `MyLogger` instance into `MyService`.
- If **any other service** in that **same request** (like `AnotherService`) also depends on `MyLogger`, it receives the **exact same instance**.
- When a **new HTTP request** arrives, the service container creates and injects a **brand new** `MyLogger` instance, **totally unrelated** to the previous one.

```
                       ┌─ Your Web App ──────┐                              MyLogger
HTTP Request 1 ──────▶ │ MyService           │ ◀── MyLogger (1) ◀─┐             │
                       │ (uses MyLogger)     │          │         │    AddScoped<MyLogger>()
                       │                     │ ◀────────┘         │             │
                       │ AnotherService      │  (same instance)   ├── IServiceProvider ◀┘
HTTP Request 2 ──────▶ │ (uses MyLogger)     │ ◀── MyLogger (2) ◀─┘
                       └─────────────────────┘
   Request 1 shares instance (1); request 2 gets a new instance (2)
```

> **Scoped lifetime services are created once per HTTP request and reused within that request.**

`GameStoreContext` is registered as **scoped** by `AddSqlite`, which is why `MigrateDb` has to create a scope to get one outside of a request.

### Singleton

Say `MyLogger` is **not cheap to instantiate** and keeps track of **state that should be shared with all classes** that request it during the **entire lifetime of the application**. In that case, register it with **`AddSingleton`**:

```csharp
builder.Services.AddSingleton<MyLogger>();
```

- When an **HTTP request** arrives, `IServiceProvider` resolves, constructs and injects a **new** `MyLogger` instance into `MyService` (only the very first time).
- If **any other service** in that **same request** (like `AnotherService`) also depends on `MyLogger`, it receives the **exact same instance**.
- When a **new HTTP request** arrives, the service container **once again provides the same instance** to any class that requests it, and keeps doing so **until the application shuts down**.

```
                       ┌─ Your Web App ──────┐                              MyLogger
HTTP Request 1 ──────▶ │ MyService           │ ◀── MyLogger (1) ◀───── IServiceProvider
                       │ (uses MyLogger)     │         │  │                     ▲
                       │                     │ ◀───────┘  │         AddSingleton<MyLogger>()
                       │ AnotherService      │            │
HTTP Request 2 ──────▶ │ (uses MyLogger)     │ ◀──────────┘
                       └─────────────────────┘
   Every class, in every request, gets the same instance (1)
```

> **Singleton lifetime services are created the first time they are requested and reused across the application lifetime.**

### Comparing the three lifetimes

| Lifetime | Registration | New instance created | Good for |
| --- | --- | --- | --- |
| **Transient** | `AddTransient<T>()` | Every time it's requested | Lightweight, stateless services |
| **Scoped** | `AddScoped<T>()` | Once per HTTP request | State shared within one request (like `GameStoreContext`) |
| **Singleton** | `AddSingleton<T>()` | Once, the first time it's requested | Expensive to create, or state shared across the whole app |

### Why `GameStoreContext` is scoped

This line in `Program.cs` **registers** `GameStoreContext` in the service container (`IServiceProvider`) with a **scoped** lifetime:

```csharp
builder.Services.AddSqlite<GameStoreContext>(connString);
```

Under the hood, `AddSqlite` does more than this, but the key part is equivalent to:

```csharp
builder.Services.AddScoped<GameStoreContext>();
```

That line doesn't need to be written; `AddSqlite` already does it. Because the context is registered, it can be **injected anywhere** in the codebase.

Being scoped means a **new `DbContext` instance is created and disposed for every HTTP request**. This matters because:

- **Database connections are limited and relatively expensive.** A scoped context makes sure connections are opened and closed efficiently.
- **`DbContext` is not thread safe.** Sharing a single instance across multiple (concurrent) requests would lead to concurrency issues.
- **Transactions:** a separate context per request makes it easier to manage transactions and keeps data consistent within a single unit of work, without interference from other requests.
- **Memory usage:** a `DbContext` keeps track of changes to entities over its lifetime. Reusing one across requests would keep growing that tracking. A scoped context is **short-lived**, which reduces memory overhead and can improve performance.

### Injecting `GameStoreContext` into an endpoint

Since `GameStoreContext` is registered in the service container, an endpoint can receive it just by **declaring it as a parameter** of its handler:

```csharp
group.MapPost("/", (CreateGameDto newGame, GameStoreContext dbContext) =>
{
    // ...
});
```

- `newGame` is bound from the **request body** (JSON).
- `dbContext` isn't in the request: Minimal APIs see that `GameStoreContext` is a **registered service** and ask `IServiceProvider` for it.
- At **runtime**, ASP.NET Core takes care of **resolving and providing** that instance, **without us having to do anything else**: no `new`, no extra setup and no attribute. Declaring the parameter is enough.
- Because it's **scoped**, the handler gets the context instance **for the current request**, which is disposed when the request ends.

### Creating entities in the `POST` endpoint

Instead of building a `GameDto` by hand and adding it to the in-memory list, the `POST` endpoint now creates a **`Game` entity** and adds it to the `DbContext`:

```csharp
group.MapPost("/", (CreateGameDto newGame, GameStoreContext dbContext) =>
{
    Game game = new()
    {
        Name = newGame.Name,
        Genre = dbContext.Genres.Find(newGame.GenreId),
        GenreId = newGame.GenreId,
        Price = newGame.Price,
        ReleaseDate = newGame.ReleaseDate
    };

    dbContext.Games.Add(game);
    dbContext.SaveChanges();

    GameDto gameDto = new(
        game.Id,
        game.Name,
        game.Genre!.Name,
        game.Price,
        game.ReleaseDate);

    return Results.CreatedAtRoute(GetGameEndpointName, new { id = game.Id }, gameDto);
});
```

- **`CreateGameDto` → `Game`:** the endpoint maps the incoming DTO into an entity, the type EF Core knows how to save.
- **`GenreId` instead of a genre name:** a `Game` points to a `Genre` row by its id (the foreign key), so `CreateGameDto` now receives **`int GenreId`** instead of `string Genre`:

  ```csharp
  public record class CreateGameDto(
      [Required][StringLength(50)] string Name,
      int GenreId,
      [Range(1, 100)] decimal Price,
      DateOnly ReleaseDate
  );
  ```

  The request body sends the id of one of the seeded genres:

  ```json
  { "name": "Minecraft", "genreId": 5, "price": 19.99, "releaseDate": "2011-11-18" }
  ```

- **`dbContext.Genres.Find(newGame.GenreId)`** looks up the `Genre` by its primary key, so `game.Genre` is filled in and its name can be returned in the response.
  - **`Find` checks the context first.** If that `Genre` is already **tracked** by the context, it returns it **without querying the database**. Otherwise it queries SQLite.
  - **`Find` returns `null` if no genre has that id.** Then `game.Genre!.Name` throws a `NullReferenceException`, and the request fails with a **`500 Internal Server Error`** (for example, with `"genreId": 99`).
- **`dbContext.Games.Add(game)`** adds the brand new entity to the `DbContext`, so EF Core and the context **start tracking** it (as *Added*) as something that will need to be stored in the database. Nothing is written to the database yet.
  - **`dbContext.Add(game)`** works as well: EF Core figures out the `DbSet` from the entity's type. Using **`dbContext.Games.Add(game)`** is just more **explicit** about where the entity is going.
- **`dbContext.SaveChanges()`** takes **all the changes EF Core has tracked so far** (here, the addition of the new entity) and **translates them into the SQL statements** that need to run against the database. In this case, an `INSERT` of a new record into the `Games` table. SQLite generates the `Id`, and EF Core sets it on `game.Id` afterwards.
- **`Game` → `GameDto`:** the response still returns a DTO, never the entity itself, built from the saved `game` (with its new `Id` and genre name). `game.Genre!` uses the **`!` null-forgiving operator**.

  - `Game.Genre` is declared as `Genre?` (nullable), and `Find` returns `Genre?`, so without `!` the compiler warns **`CS8602: Dereference of a possibly null reference`**.
  - `!` tells the compiler "trust me, this isn't null here", based on the assumption that the client sends the id of an **existing** genre.
  - `!` **only silences the warning**. It doesn't check anything at runtime and doesn't make the value non-null. If the genre doesn't exist, `game.Genre` **is** null and `.Name` throws a `NullReferenceException` (a `500` response).
  - VS Code may show **`IDE0370: Suppression is unnecessary`** on that `!`. The build itself still reports `CS8602` when the `!` is removed, so the `!` is what keeps the build warning-free.

#### Why the response returns a `GameDto` and not the entity

Returning the `Game` entity directly (`Results.CreatedAtRoute(..., game)`) would serialize **all of its properties**, including the `GenreId` foreign key and the **whole `Genre` object**:

```json
{
  "id": 2,
  "name": "Minecraft",
  "genreId": 5,
  "genre": {
    "id": 5,
    "name": "Kids and Family"
  },
  "price": 19.99,
  "releaseDate": "2011-11-18"
}
```

Before switching to the database, the response had **`genre` as a plain string**. Returning the entity would **change the contract** of the response the client receives, which shouldn't happen: clients already depend on that shape.

So the endpoint maps the saved entity into a **`GameDto`**, which keeps the original contract:

```json
{
  "id": 2,
  "name": "Minecraft",
  "genre": "Kids and Family",
  "price": 19.99,
  "releaseDate": "2011-11-18"
}
```

**Rule: don't return internal entities back to the client.** Entities are an **internal** detail of the API (how data is stored in the database); DTOs are what the API **exposes**. Returning entities would:

- **Couple the contract to the database model:** any change to an entity (a new column, a renamed property, a new relationship) would leak into the responses and could break clients.
- **Expose data the client shouldn't see or doesn't need**, like foreign keys (`GenreId`) or, in other entities, internal fields.
- **Return more data than needed**, like the whole nested `Genre` object.

This is one of the main reasons to keep **entities** (how data is stored) separate from **DTOs** (the contract with the client): the database model can change without breaking clients.

- **The DTO is a contract with the client, and it must be kept at all times.** Here, the response still has `"genre": "Fighting"` as a plain string, exactly as before, **even though the internal structure changed** (games now store a `GenreId` pointing to a `Genre` row).
- **The internal structure (entities, database) can change at any time.** Keeping it separate from the DTOs gives the API that **flexibility**, without breaking the contract.

That's all it takes to make the `POST` endpoint work with the database: create the entity, add it to the context, and save the changes.

### Mapping entities and DTOs (`GameMapping`)

The `POST` endpoint got too big, with too much going on in it. To simplify it, the mapping logic between DTOs and entities moves to its own class, `Mapping/GameMapping.cs`:

```csharp
using GameStore.Api.Dtos;
using GameStore.Api.Entities;

namespace GameStore.Api.Mapping;

public static class GameMapping
{
    public static Game ToEntity(this CreateGameDto game)
    {
        return new Game()
        {
            Name = game.Name,
            GenreId = game.GenreId,
            Price = game.Price,
            ReleaseDate = game.ReleaseDate
        };
    }

    public static GameDto ToDto(this Game game)
    {
        return new(
            game.Id,
            game.Name,
            game.Genre!.Name,
            game.Price,
            game.ReleaseDate
        );
    }
}
```

- It's a **static class** with **extension methods** (`this CreateGameDto game`, `this Game game`), the same idea as `MapGamesEndpoints` and `MigrateDb`. So they're called as if they were methods of the DTO or entity: `newGame.ToEntity()`, `game.ToDto()`.
- **`ToEntity`** maps the incoming `CreateGameDto` into a `Game` entity.
- **`ToDto`** maps a `Game` entity into the `GameDto` returned to the client. The `!` on `game.Genre` (explained above) now lives here.

#### Why extension methods instead of a mapping library

A **mapping library** like **AutoMapper** (a very popular choice) could map all these fields automatically, from the entity to the DTO and from the DTO to the entity. But here there are **very few properties**, so simple extension methods are enough:

- They do the mapping in a **very explicit** way: every property assignment is visible in the code.
- They're **very easy to understand**, with nothing hidden and no extra configuration.
- There's **no need for a fully fledged library** just for this little mapping, and no extra NuGet package to add.

A library like AutoMapper starts to make sense only when the scenario is **really complex**: tons of properties to map, many entities and DTOs, and so on. For a case this simple, extension methods are good enough.

The `POST` endpoint after the refactor:

```csharp
group.MapPost("/", (CreateGameDto newGame, GameStoreContext dbContext) =>
{
    Game game = newGame.ToEntity();
    game.Genre = dbContext.Genres.Find(newGame.GenreId);

    dbContext.Games.Add(game);
    dbContext.SaveChanges();

    return Results.CreatedAtRoute(GetGameEndpointName, new { id = game.Id }, game.ToDto());
});
```

- **`Genre` is set in the endpoint, not in `ToEntity`:** looking it up needs the `DbContext`, and `GameMapping` doesn't have one. It's a static class, so the context can't be injected into it.
  - `ToEntity` **could** receive the context as an extra parameter (`ToEntity(this CreateGameDto game, GameStoreContext dbContext)`), but it's **kept out on purpose**: `ToEntity` only cares about the **DTO**, and the mapping class only **converts between types**, without touching the database.
  - So `ToEntity` sets `GenreId` from the DTO, and the endpoint, which already has the injected `dbContext`, loads the `Genre` with `Find`.
  - The genre entity still has to be **attached to the game**, which is why `game.Genre = dbContext.Genres.Find(newGame.GenreId);` stays in the endpoint. `GenreId` alone is enough for EF Core to **save** the game (it's the foreign key that goes into the `INSERT`), but `game.ToDto()` reads `game.Genre!.Name` for the response, so the `Genre` object has to be loaded too.
- The endpoint now reads as the steps it performs: **map** the DTO to an entity, **load** the genre, **add** and **save**, then **map** back to a DTO for the response.
- `GamesEndpoints.cs` needs `using GameStore.Api.Mapping;` to see the extension methods.

### Using `GameStoreContext` in the `GET /games/{id}` endpoint

The next endpoint to switch to the database is **get by id**. The first step is the same as in `POST`: receive the context as a **new parameter** of the handler lambda:

```csharp
group.MapGet("/{id}", (int id, GameStoreContext dbContext) =>
{
    // ...
})
.WithName(GetGameEndpointName);
```

- `id` is bound from the **route** (`/games/{id}`).
- `dbContext` is resolved from the **service container** for the current request, as in `POST`.

By declaring it as a parameter, the context is **injected through DI** into the handler **at runtime**.

Then the first line of the handler changes to use the **context** and the **`Game` entity** instead of the in-memory list of DTOs:

```csharp
// Before
GameDto? game = games.Find(game => game.Id == id);

// After
Game? game = dbContext.Games.Find(id);
```

- **`dbContext.Games.Find(id)`** looks up a `Game` by its **primary key**. Like with genres, it checks the entities the context is already tracking first, and otherwise queries the database.
- It returns **`Game?`**: `null` when no game has that id, so the `game is null ? Results.NotFound() : ...` check still works.
- The result is now a **`Game` entity**, not a `GameDto`.
- **`Find` is a very efficient way to get an entity by id:** it first tries to find the game among the games **already pulled into memory** by the context (the ones it's tracking), and only **goes to the database if needed**.

#### Which DTO should get by id return? (`GameDetailsDto`)

The endpoint shouldn't return the **data model** (the `Game` entity), it should return a **DTO**. But `GameDto` isn't a good fit here: it has the genre as a **string**.

- For **one game**, the client most likely wants the **genre id**, to use it in the UI. Imagine a page to edit a game where the user picks the genre from a **dropdown list**: the client has to select the matching option in that list, and that's easy with an id but just too complicated with a name.
- The **string works fine for a summary** of all the games (a list or table where the genre name is just displayed).

So instead of modifying `GameDto`, there's a **brand new DTO** for the details of one game, with `GenreId` instead of `Genre`, in `Dtos/GameDetailsDto.cs`:

```csharp
namespace GameStore.Api.Dtos;

public record class GameDetailsDto(
    int Id,
    string Name,
    int GenreId,
    decimal Price,
    DateOnly ReleaseDate);
```

`GameDto` stays as it is, so its contract doesn't change for the endpoints that return it.

A new mapping method in `GameMapping` maps a `Game` entity into a `GameDetailsDto`:

```csharp
public static GameDetailsDto ToGameDetailsDto(this Game game)
{
    return new(
        game.Id,
        game.Name,
        game.GenreId,
        game.Price,
        game.ReleaseDate
    );
}
```

And the endpoint returns it:

```csharp
group.MapGet("/{id}", (int id, GameStoreContext dbContext) =>
{
    Game? game = dbContext.Games.Find(id);

    return game is null ? Results.NotFound() : Results.Ok(game.ToGameDetailsDto());
})
.WithName(GetGameEndpointName);
```

- It only needs **`game.GenreId`**, which is a column of the `Games` table, so it's always loaded by `Find`. Unlike `ToDto`, it doesn't read `game.Genre`, so **the `Genre` doesn't have to be loaded** and there's no `!`.
- The response now has the genre id:

  ```json
  { "id": 1, "name": "Minecraft", "genreId": 5, "price": 19.99, "releaseDate": "2011-11-18" }
  ```

- An id that doesn't exist still returns **`404 Not Found`**.

#### Renaming `GameDto` to `GameSummaryDto`

With `GameDetailsDto` in place, `GameDto` gets a more proper name: **`GameSummaryDto`**, in `Dtos/GameSummaryDto.cs`:

```csharp
namespace GameStore.Api.Dtos;

public record class GameSummaryDto(
    int Id,
    string Name,
    string Genre,
    decimal Price,
    DateOnly ReleaseDate);
```

- The new name more clearly reflects that it's a **summary** of a game, with the genre as a **string** (its name) and not as an id.
- The two DTOs now read side by side: **`GameSummaryDto`** (genre name, for lists) and **`GameDetailsDto`** (genre id, for one game).
- Only the **C# type name** changes. The JSON the client receives is exactly the same, so the **contract doesn't change**.
- Every reference is updated too: the in-memory list (`List<GameSummaryDto>`), the `PUT` endpoint and the return type of `ToDto` in `GameMapping`. The in-memory `games` list is **going away soon** (once every endpoint uses the database); for now its type changes to `GameSummaryDto` **just to avoid compilation errors**. (Sections earlier in this README still say `GameDto`, since that was its name at that point.)
- The mapping method is renamed too, from **`ToDto`** to **`ToGameSummaryDto`**, so its name says exactly what it returns and matches `ToGameDetailsDto`:

  ```csharp
  public static GameSummaryDto ToGameSummaryDto(this Game game)
  ```

  The `POST` endpoint now returns `game.ToGameSummaryDto()`. (Earlier sections still say `ToDto`, its name at that point.)

#### `POST` returns a `GameDetailsDto`

The `POST` endpoint now returns the created game as a **`GameDetailsDto`** instead of a `GameSummaryDto`:

```csharp
return Results.CreatedAtRoute(
    GetGameEndpointName,
    new { id = game.Id },
    game.ToGameDetailsDto());
```

- It makes more sense for the client to get back the **genre id** of the created game, the same value it just sent in `CreateGameDto`, rather than the genre as a string.
- It's **consistent with `GET /games/{id}`**: the `201 Created` response has a `Location` header pointing to that endpoint, and now both return the same shape for one game.

```json
{ "id": 3, "name": "Final Fantasy XIV", "genreId": 2, "price": 59.99, "releaseDate": "2010-09-30" }
```

#### The genre lookup isn't needed anymore

Since `POST` now returns a `GameDetailsDto`, which has only the **genre id** and not the genre as an actual object, this line is removed from the endpoint:

```csharp
game.Genre = dbContext.Genres.Find(newGame.GenreId);
```

- It was only there because the **mapping to `GameSummaryDto`** needed `game.Genre.Name` for the response.
- To **save** the game, `GenreId` (set by `ToEntity`) is enough: EF Core writes it as the **foreign key** in the `Games` table, which is what links the game to its genre. The `Genre` navigation property doesn't have to be populated.
- One less query to the database on every `POST`.

The endpoint now:

```csharp
group.MapPost("/", (CreateGameDto newGame, GameStoreContext dbContext) =>
{
    Game game = newGame.ToEntity();

    dbContext.Games.Add(game);
    dbContext.SaveChanges();

    return Results.CreatedAtRoute(
        GetGameEndpointName,
        new { id = game.Id },
        game.ToGameDetailsDto());
});
```

A `genreId` that doesn't exist still fails with a `500`, but now for a different reason: there's no `NullReferenceException` anymore, and instead `SaveChanges` fails because the database rejects the `INSERT` with a **`FOREIGN KEY constraint failed`** error.

### Using `GameStoreContext` in the `PUT /games/{id}` endpoint

The first thing to do for `PUT` is to update **`UpdateGameDto`** so it receives a **genre id** instead of a genre string, just like `CreateGameDto`:

```csharp
public record class UpdateGameDto(
    [Required][StringLength(50)] string Name,
    int GenreId,
    [Range(1, 100)] decimal Price,
    DateOnly ReleaseDate
);
```

- The `Game` entity stores the genre as a **foreign key** (`GenreId`), so that's what the client sends when updating a game.
- It matches what `GET /games/{id}` returns (`GameDetailsDto` has `GenreId`), so a client can load a game, change it, and send it back.
- The `PUT` request body in `games.http` now sends `"genreId": 1` instead of `"genre": "Fighting"`.

Then `GameMapping` gets a new method to map an **`UpdateGameDto`** into a **`Game` entity**:

```csharp
public static Game ToEntity(this UpdateGameDto game, int id)
{
    return new Game()
    {
        Id = id,
        Name = game.Name,
        GenreId = game.GenreId,
        Price = game.Price,
        ReleaseDate = game.ReleaseDate
    };
}
```

- It's also called **`ToEntity`**, an **overload** of the one for `CreateGameDto`. Since `this` extends a different type (`UpdateGameDto` instead of `CreateGameDto`), C# picks the right one based on the DTO it's called on: `newGame.ToEntity()` vs `updatedGame.ToEntity(id)`.
- It receives an extra **`int id`** parameter: `UpdateGameDto` doesn't come with an `Id` (the id comes from the **route**, `/games/{id}`), but the returned entity should have one, because the client specified that it wants to **replace a very specific game**, the one with that id. So `Id = id` sets it on the new entity.
- Extension methods can take more parameters after the `this` one; they're passed normally in the call.

Finally, the `PUT` endpoint uses the context:

```csharp
group.MapPut("/{id}", (int id, UpdateGameDto updatedGame, GameStoreContext dbContext) =>
{
    var existingGame = dbContext.Games.Find(id);

    if (existingGame is null)
    {
        return Results.NotFound();
    }

    dbContext.Entry(existingGame)
             .CurrentValues
             .SetValues(updatedGame.ToEntity(id));

    dbContext.SaveChanges();

    return Results.NoContent();
});
```

- **`GameStoreContext dbContext`** is injected as a new parameter, as in `POST` and `GET /games/{id}`.
- **`dbContext.Games.Find(id)`** loads the existing game. If it doesn't exist, the endpoint returns **`404 Not Found`**.
- After making sure there's an existing game, the goal is to **locate its entry inside the context** and **replace its values** with the brand new entity built from the DTO.
- **`dbContext.Entry(existingGame)`** locates the **current entry** of that entity inside the context: EF Core's **tracking information** for it (an `EntityEntry`).
- **`.CurrentValues`** are the entity's current property values, as tracked by the context.
- **`.SetValues(updatedGame.ToEntity(id))`** copies the values of the new entity (built from the DTO with the `ToEntity(id)` mapping) **onto the tracked entity**, property by property. EF Core compares them with the original values and marks **only the properties that actually changed** as *Modified*.
- **`dbContext.SaveChanges()`** translates those changes into an **`UPDATE`** statement on the `Games` table. If nothing changed, no `UPDATE` is sent.
- The endpoint returns **`204 No Content`**, as before.

So with that one line, the existing entity's values are **replaced** with the values of the brand new entity that comes from the DTO. Strictly, `existingGame` stays the same object: `SetValues` **copies the new values into it**, it doesn't swap the object. `SaveChanges()` then makes sure the changes are **sent to the database**.

`SetValues` updates the entity the context is **already tracking**, instead of attaching a second `Game` instance with the same id (which EF Core wouldn't allow, since `Find` is already tracking one).

### Using `GameStoreContext` in the `GET /games` endpoint

To start querying for **all the available games**, the "get all" endpoint stops using the in-memory `games` list. As usual, it first receives the `GameStoreContext` instance as a parameter. Then, instead of returning entities, it transforms each `Game` into its corresponding **`GameSummaryDto`** with a **projection**, using LINQ's **`Select`** method:

```csharp
group.MapGet("/", (GameStoreContext dbContext) =>
    dbContext.Games
             .Select(game => game.ToGameSummaryDto()));
```

- **`dbContext.Games`** is the `DbSet<Game>`, which represents all the rows of the `Games` table. It's an `IQueryable<Game>`: a query that hasn't run yet.
- **`.Select(...)`** is a **projection**: it maps each element into something else, here each `Game` entity into a `GameSummaryDto`, using the `ToGameSummaryDto` mapping. The result is the list of DTOs, so no entity is returned to the client.
- For every game, the response has the **genre as a string** (its name), not the genre id. That's what the client expects for a **summary view** of all the available games, like a list or table where the genre is just displayed. (`GET /games/{id}` returns the genre id instead, for editing one game.)
- The query runs when the response is **serialized to JSON**, which goes through the results.

**This isn't enough yet.** `ToGameSummaryDto` reads `game.Genre!.Name`, but the query only loads the `Games` table, so **`game.Genre` is `null`** for every game. Calling `GET /games` fails with a `NullReferenceException` (from `GameMapping.ToGameSummaryDto`) and a `500` response. The `Genre` of each game has to be loaded along with it.

#### Loading the genre with `Include`

To load each game's `Genre` along with it, the query uses **`Include`**:

```csharp
group.MapGet("/", (GameStoreContext dbContext) =>
    dbContext.Games
             .Include(game => game.Genre)
             .Select(game => game.ToGameSummaryDto()));
```

- Without it, the query only pulls the **games**, not the **attached genre**, so `game.Genre` comes **empty** (`null`) and the mapping can't read the genre's name.
- **`.Include(game => game.Genre)`** tells EF Core to also load the related `Genre` of every game, in the **same query** (a SQL `JOIN` between `Games` and `Genres`). This is called **eager loading**.
- Now `ToGameSummaryDto` can pull out `game.Genre!.Name`, and the response has the genre as a string:

  ```json
  [
    { "id": 1, "name": "Minecraft", "genre": "Kids and Family", "price": 19.99, "releaseDate": "2011-11-18" },
    { "id": 4, "name": "Final Fantasy XIV", "genre": "Roleplaying", "price": 59.99, "releaseDate": "2010-09-30" }
  ]
  ```

- `Include` is an extension method from EF Core, so `GamesEndpoints.cs` needs **`using Microsoft.EntityFrameworkCore;`**.

#### Skipping change tracking with `AsNoTracking`

```csharp
group.MapGet("/", (GameStoreContext dbContext) =>
    dbContext.Games
             .Include(game => game.Genre)
             .Select(game => game.ToGameSummaryDto())
             .AsNoTracking());
```

- By default, EF Core keeps track of **every entity it pulls out** of the database (**change tracking**), so it can detect changes later and save them with `SaveChanges`.
- Here, that's **wasted resources**, especially with many games: the results are returned to the client **right away**, in a single operation, and **no updates** are made to them.
- **`.AsNoTracking()`** tells EF Core that it **doesn't need to track** the returned entities: they're just sent back to the client **as is**. This **improves the performance** of the query.
- It's a very good optimization to **always** use in **read-only** queries like this one.

### Using `GameStoreContext` in the `DELETE /games/{id}` endpoint

First, the `GameStoreContext` is introduced via DI as a new parameter. Then the way the entity is removed changes:

```csharp
group.MapDelete("/{id}", (int id, GameStoreContext dbContext) =>
{
    dbContext.Games
             .Where(game => game.Id == id)
             .ExecuteDelete();

    return Results.NoContent();
});
```

There are a couple of ways to remove an entity. The most efficient one is with **`Where`** plus **`ExecuteDelete`**:

- **`.Where(game => game.Id == id)`** selects **just the one entity** that needs to be removed (it builds the `WHERE Id = @id` part of the query).
- **`.ExecuteDelete()`** runs a **`DELETE`** statement **directly in the database** for the rows matched by the `Where`, **right away**.
  - The game is **never loaded** into memory, and there's **no change tracking** and **no `SaveChanges()`** call. It's a single round trip to the database.
  - It's available since **EF Core 7**, and it needs `using Microsoft.EntityFrameworkCore;`.
- This syntax is known as a **batch delete** (a **bulk operation**, since it can delete every row the `Where` matches, not only one). It's very efficient because there's no need to first find the entity, have EF Core keep track of the fact that it's going to be deleted, and then save the deletion. It goes to the database **in one shot**, as a single `DELETE FROM "Games" WHERE "Id" = @id` statement, and the database removes the matching row right away. Then the endpoint just returns `204 No Content`.

The other way is to load the entity first and then remove it, which takes **two** round trips (a `SELECT`, then a `DELETE`):

```csharp
var game = dbContext.Games.Find(id);
if (game is not null)
{
    dbContext.Games.Remove(game);
    dbContext.SaveChanges();
}
```

The endpoint still returns **`204 No Content`**, even if no game has that id: deleting something that doesn't exist leaves the same end result (the game isn't there), so `DELETE` stays **idempotent**.

### Removing the in-memory list of games

With every endpoint (`GET /games`, `GET /games/{id}`, `POST`, `PUT` and `DELETE`) now using `GameStoreContext`, the API no longer needs any **in-memory list of games**, so the entire `games` list (and its 3 hardcoded games) is removed from `GamesEndpoints.cs`.

- All the data now comes from, and is **persisted** in, the **SQLite database**, so it survives app restarts.
- The **concurrency** concern of the shared static list (see [Concurrency](#concurrency)) goes away too: each request gets its own **scoped** `DbContext`, and the database handles concurrent access.

With that, the API is completely moved to a REST API that's ready to interact with a **database**, both for **querying** entities and for **creating, updating and deleting** them.

## Asynchronous programming

There's one more concept to learn and apply to the REST API: the **asynchronous programming model**, and why it's so important.

### The breakfast analogy

To understand asynchronous programming, think about a common scenario: **making breakfast**.

**Synchronous way (about 30 minutes):**

1. Heat the pan for a few minutes.
2. When it's ready, fry some eggs.
3. After the eggs are ready, bring up the toaster and toast the bread.
4. When the bread is ready, add jam or peanut butter on it.
5. Finally, pour some orange juice.

**Asynchronous way (about 15 minutes):**

1. Start heating the pan.
2. **While that happens**, start toasting the bread.
3. **While those two happen**, pour the orange juice.
4. When the pan is ready, go back to it and fry the eggs.
5. When the bread is toasted, go back to it and add the jam or peanut butter.

```
Synchronous (30 min)          Asynchronous (15 min)

Heat pan                      Heat pan  +  Toast bread  +  Pour juice
   ↓                             ↓              ↓
Fry eggs                      Fry eggs  +  Add jam
   ↓
Toast bread
   ↓
Add jam
   ↓
Pour juice
```

- The first approach is **synchronous**: a new task doesn't start until the previous one is **completed**.
- The second approach is **asynchronous**: instead of waiting for a task to complete before starting the next one, you **start as many tasks as you can**, and turn your attention to each task **when it's ready**, to continue with its next step.

Breakfast is done in much less time, and the rest of the time can be spent enjoying it.

### Asynchronous programming in ASP.NET Core

ASP.NET Core apps can work the same way. The **Kestrel web server** is the cook:

```
Clients ──▶ Web server ──async──▶ Endpoint ──async──▶ DbContext ──async──▶ Database
        ◀──            ◀───────            ◀───────             ◀───────
```

1. A client sends a request to the web server.
2. The endpoint starts handling the request **asynchronously**, so the web server is **immediately free** to start handling the **next request**.
3. The endpoint starts an asynchronous call to the `DbContext`, and the `DbContext` requests the data **asynchronously** from the database. Meanwhile, the web server is already serving other requests, also asynchronously.
4. When the database eventually returns the data, the `DbContext` **resumes** its work and sends the data back to the endpoint.
5. The endpoint transforms the entities into DTOs and sends them back to the web server, which responds to the original client request.

The app keeps starting other tasks asynchronously and resuming work whenever it's needed.

Technically, while a request waits for the database (an **I/O operation**), the **thread** that was handling it isn't blocked doing nothing: it goes back to the **thread pool** and can serve other requests. When the data arrives, the work continues on an available thread. A single request isn't necessarily faster; the gain is that the server can handle **many more requests at the same time** with the same threads.

### Benefits of the asynchronous programming model

- **Improved performance:** avoids **blocking callers**, freeing them up for other tasks. This also results in better overall **responsiveness**.
- **Improved scalability:** the app can handle **more requests and users simultaneously**, without getting bogged down waiting for **I/O operations** (like database calls) to complete.
- **Simplified code:** asynchronous code is simple to write with **`Task` objects** and the **`async` and `await` keywords**, a simple and intuitive way of writing it, as opposed to dealing with **threads and callbacks** directly.

### Making the endpoints asynchronous

#### `GET /games` with `ToListAsync`

The way the endpoint talks to the `DbContext` changes: instead of just returning the games, it gets back a **`Task`** that can be **awaited** until the operation actually completes. That way ASP.NET Core **doesn't have to block** on the operation until it's done.

**Anything that goes out of the process** (the database, the file system, the network) should return a `Task` that can be awaited, and **resumed later** when the operation completes.

```csharp
group.MapGet("/", async (GameStoreContext dbContext) =>
    await dbContext.Games
                   .Include(game => game.Genre)
                   .Select(game => game.ToGameSummaryDto())
                   .AsNoTracking()
                   .ToListAsync());
```

- **`.ToListAsync()`** runs the query and turns the results into a list **asynchronously**. It doesn't return a `List<GameSummaryDto>`, it returns a **`Task<List<GameSummaryDto>>`**, so the runtime can wait for that task and **resume** when the games actually come back from the database.
- **The `Async` suffix convention:** methods that return a `Task` (that will contain the result) instead of the actual object are named with the **`Async` suffix** (`ToListAsync`, `FindAsync`, `SaveChangesAsync`). Many libraries follow it.
  - Prefer the **asynchronous versions** of methods when calling these kinds of APIs.
  - Use the **same convention** when writing your own asynchronous methods.
- **`async` and `await`:** the lambda is marked **`async`**, and **`await`** goes before `dbContext.Games`. This clearly signals to the compiler that the code runs **asynchronously** and has to **await the task** to complete before returning the data to the client.
  - In this one-liner it may not be strictly necessary (returning the `Task` directly would also work, since ASP.NET Core awaits it), but `async`/`await` is used anyway, for **convention** and to keep things **safe and simple to understand**.

#### The other endpoints

The same convention applies to all the other endpoints, so every database operation runs asynchronously. Each lambda is marked `async`, and each synchronous call is replaced by its `Async` version with `await`:

| Endpoint | Before | After |
| --- | --- | --- |
| `GET /games/{id}` | `dbContext.Games.Find(id)` | `await dbContext.Games.FindAsync(id)` |
| `POST /games` | `dbContext.SaveChanges()` | `await dbContext.SaveChangesAsync()` |
| `PUT /games/{id}` | `dbContext.Games.Find(id)` and `dbContext.SaveChanges()` | `await dbContext.Games.FindAsync(id)` and `await dbContext.SaveChangesAsync()` |
| `DELETE /games/{id}` | `.ExecuteDelete()` | `await ....ExecuteDeleteAsync()` |

##### `GET /games/{id}`

```csharp
group.MapGet("/{id}", async (int id, GameStoreContext dbContext) =>
{
    Game? game = await dbContext.Games.FindAsync(id);

    return game is null ?
        Results.NotFound() : Results.Ok(game.ToGameDetailsDto());
})
.WithName(GetGameEndpointName);
```

- The lambda gets **`async`**, so it's an asynchronous operation, and **every operation that goes outside the process** has to be awaited. Here, that's the line that finds the game.
- Just adding `await` before `dbContext.Games.Find(id)` doesn't work: **`Find` isn't awaitable**, it returns a plain `Game?`, so the compiler reports an error. It has to become **`FindAsync`**, which returns an awaitable (a `ValueTask<Game?>`, a lighter kind of `Task` that's awaited the same way).
- Just like in `GET /games`, ASP.NET Core **starts a task** to find the game and **comes back to it** when the game is actually retrieved from the database.

##### `POST /games`

```csharp
group.MapPost("/", async (CreateGameDto newGame, GameStoreContext dbContext) =>
{
    Game game = newGame.ToEntity();

    dbContext.Games.Add(game);
    await dbContext.SaveChangesAsync();

    return Results.CreatedAtRoute(
        GetGameEndpointName,
        new { id = game.Id },
        game.ToGameDetailsDto());
});
```

- The lambda gets **`async`**, so it's now an asynchronous operation.
- The only operation to await is **saving the changes**: **`SaveChangesAsync()`** is the **only call that goes outside the process**, sending the `INSERT` to the database.
- **`dbContext.Games.Add(game)`** stays synchronous: it only starts **tracking** the new entity **in memory** and doesn't touch the database.
- EF Core also has an **`AddAsync`** method, but it isn't needed here. It only exists for special **key generation** cases (value generators that need to go to the database, like SQL Server's HiLo), which SQLite doesn't use, so plain **`Add`** is the right choice.

##### `PUT /games/{id}`

```csharp
group.MapPut("/{id}", async (int id, UpdateGameDto updatedGame, GameStoreContext dbContext) =>
{
    var existingGame = await dbContext.Games.FindAsync(id);

    if (existingGame is null)
    {
        return Results.NotFound();
    }

    dbContext.Entry(existingGame)
             .CurrentValues
             .SetValues(updatedGame.ToEntity(id));

    await dbContext.SaveChangesAsync();

    return Results.NoContent();
});
```

- The lambda gets **`async`**, and there are **two** operations that go outside the process, so both are awaited:
  - **`FindAsync(id)`** loads the existing game from the database.
  - **`SaveChangesAsync()`** sends the `UPDATE` to the database.
- **`Entry(...).CurrentValues.SetValues(...)`** stays synchronous: it only changes the **tracked values in memory**, without going to the database.

##### `DELETE /games/{id}`

```csharp
group.MapDelete("/{id}", async (int id, GameStoreContext dbContext) =>
{
    await dbContext.Games
                   .Where(game => game.Id == id)
                   .ExecuteDeleteAsync();

    return Results.NoContent();
});
```

- The lambda gets **`async`**, and the batch delete becomes **`ExecuteDeleteAsync()`**, which is awaited because it sends the `DELETE` straight to the database.
- **`Where(...)`** stays as it is: it only **builds the query**, it doesn't run anything. The query runs when `ExecuteDeleteAsync()` is called.

With that, everything in `GamesEndpoints.cs` is **asynchronous**.

#### Migrating the database asynchronously (`MigrateDbAsync`)

There's one more place that should take advantage of the asynchronous programming model: `Data/DataExtensions.cs`, where **pending migrations** are applied when the app **starts**. It also has to go out and **talk to the database**, which can take time.

```csharp
public static async Task MigrateDbAsync(this WebApplication app)
{
    using var scope = app.Services.CreateScope();
    var dbContext = scope.ServiceProvider.GetRequiredService<GameStoreContext>();
    await dbContext.Database.MigrateAsync();
}
```

The method changes in a few ways:

- **Returns `Task` instead of `void`**, so whoever calls it can **await** that task. (An `async void` method can't be awaited, so the caller wouldn't know when it finishes or if it failed.)
- **`async` and `await`**, following the convention, since they simplify dealing with the task.
- **`MigrateAsync()`** instead of `Migrate()`, so the migration itself runs asynchronously.
- **Renamed to `MigrateDbAsync`**: every method that performs an asynchronous operation (and returns a `Task`) should be named with the **`Async` suffix**. That's a convention across the entire .NET / C# ecosystem.

`Program.cs` awaits it:

```csharp
await app.MigrateDbAsync();
```

- `MigrateDbAsync` returns a **`Task`**, which is what makes it an asynchronous method callers can wait on. So `Program.cs` **awaits** it: it **waits for the task to complete** before moving on to the next step.
- That next step is **`app.Run()`**, which starts accepting requests. Awaiting first guarantees the database is **fully migrated** before any request can reach an endpoint.
- Without `await`, the migration would start, `Program.cs` would move straight on to `app.Run()`, and any error thrown by the migration would go unobserved. The compiler also warns about it (`CS4014: Because this call is not awaited, execution of the current method continues before the call is completed`).

`Program.cs` uses **top-level statements**, which support `await` directly, so no extra `async Main` method is needed.



## Genres endpoint

The API can fully interact with **games**, but not with **genres**. It doesn't need an entire set of CRUD endpoints for genres, but it does need to be able to **query** them: the client has UI elements (like a genre **dropdown** when creating or editing a game) that need the list of genres, with their ids.

Applying everything so far, a new endpoint takes only a few small pieces.

### `GenreDto`

`Dtos/GenreDto.cs`, the contract for a genre sent to the client:

```csharp
namespace GameStore.Api.Dtos;

public record class GenreDto(int Id, string Name);
```

Like the other DTOs, it's a **record** (`record class`). It uses the **positional** syntax: the parameters in parentheses become its properties (`Id` and `Name`), so there are **no curly braces**, and the declaration ends with `;`.

### `GenreMapping`

`Mapping/GenreMapping.cs`, an extension method that maps a `Genre` entity into a `GenreDto`:

```csharp
public static class GenreMapping
{
    public static GenreDto ToDto(this Genre genre)
    {
        return new GenreDto(genre.Id, genre.Name);
    }
}
```

It's named `ToDto` since there's only one genre DTO. It doesn't clash with any game mapping: it extends a different type (`Genre`).

### `GenresEndpoints`

`Endpoints/GenresEndpoints.cs`, with its own **route group** and a single `GET /genres` endpoint:

```csharp
public static class GenresEndpoints
{
    public static RouteGroupBuilder MapGenresEndpoints(this WebApplication app)
    {
        var group = app.MapGroup("genres");

        // GET /genres
        group.MapGet("/", async (GameStoreContext dbContext) =>
            await dbContext.Genres
                           .Select(genre => genre.ToDto())
                           .AsNoTracking()
                           .ToListAsync());

        return group;
    }
}
```

Everything here was already used for games:

- **Extension method** on `WebApplication` and a **route group** (`/genres`).
  - It returns a **`RouteGroupBuilder`** because it returns the **route group** created by `app.MapGroup("genres")` (`return group;`), like `MapGamesEndpoints`. `Program.cs` doesn't use the returned group, but returning it lets the caller chain more settings onto the whole group (like authorization).
- **`GameStoreContext` injected** via DI as a parameter.
- **`Select`** projection into DTOs, so no entity is returned to the client.
- **`AsNoTracking`**, since it's a read-only query.
- **`async`/`await`** with **`ToListAsync`**.

There's no `Include`, since `Genre` has no navigation properties to load, and no `WithParameterValidation`, since nothing is received from the client.

### Registering it in `Program.cs`

```csharp
app.MapGamesEndpoints();
app.MapGenresEndpoints();
```

### Trying it out (`genres.http`)

A new `genres.http` file with the request:

```http
GET http://localhost:5277/genres
```

Response:

```json
[
  { "id": 1, "name": "Fighting" },
  { "id": 2, "name": "Roleplaying" },
  { "id": 3, "name": "Sports" },
  { "id": 4, "name": "Racing" },
  { "id": 5, "name": "Kids and Family" }
]
```

## Frontend integration

The last part of the course integrates this REST API with an actual **client application**: **GameStore.Frontend**, a very simple **Blazor** app with **server-side rendering**, nothing fancy. It lives in its own repository: [GameStore.Frontend](https://github.com/SamuelGaitkoski/GameStore.Frontend).

The frontend doesn't need to be coded as part of this course: it's the source code of the [Blazor Full Course For Beginners](https://www.youtube.com/watch?v=RBVIclt4sOo&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1&index=4) video. All that's needed is to **configure it to talk to the API**: its `appsettings.json` has a **`GameStoreApiUrl`** setting where the **URL of the backend** goes, the API's `http` launch profile URL:

```json
"GameStoreApiUrl":"http://localhost:5277"
```

To use them together:

1. Run the **API** (this repo), on `http://localhost:5277`.
2. Run the **frontend**, on `http://localhost:5002`, and open it in the browser.

The frontend uses the endpoints built in this course: `GET /games` for the catalog, `GET /games/{id}`, `POST /games` and `PUT /games/{id}` for the create/edit form, `DELETE /games/{id}` for the delete button, and `GET /genres` for the genre dropdown. The frontend's own [README](https://github.com/SamuelGaitkoski/GameStore.Frontend#readme) explains how it works.

## What this course covers

- Creating ASP.NET Core apps
- Understanding REST APIs
- Implementing CRUD endpoints
- Data Transfer Objects (DTOs)
- Extension methods
- Route groups
- Handling invalid inputs
- Entity Framework Core (ORM)
- The configuration system
- Dependency injection
- Service lifetimes
- Mapping entities to DTOs
- Asynchronous programming
- Frontend integration

## Tech stack

- .NET 8 SDK
- ASP.NET Core

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Visual Studio Code](https://code.visualstudio.com/)

## VS Code extensions

- [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) (Microsoft)
- [.NET Install Tool](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.vscode-dotnet-runtime) (Microsoft)
- [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) (Huachao Mao)
- [SQLite](https://marketplace.visualstudio.com/items?itemName=alexcvzz.vscode-sqlite) (alexcvzz)

Installing C# Dev Kit also installs its dependencies, the [C#](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp) extension and the .NET Install Tool.

> **IntelliCode for C# Dev Kit is deprecated.** Microsoft now recommends GitHub Copilot instead, so it's not used here. You don't lose normal C# IntelliSense without it. Completions, go-to-definition and error checking come from the C# extension that C# Dev Kit installs. IntelliCode only added AI ranking and whole-line suggestions on top, and Copilot does that job now.

## .NET CLI commands

| Command | What it does |
| --- | --- |
| `dotnet --version` | Shows the .NET SDK version in use |
| `dotnet --info` | Shows details on installed SDKs, runtimes, and environment |
| `dotnet new <template>` | Creates a new project from a template |
| `dotnet new list` | Lists the project templates available in the SDK |
| `dotnet new web -n GameStore.Api` | Creates the `GameStore.Api` project from the **ASP.NET Core Empty** template (`web`); `-n` sets the project name |

> `web` is the **ASP.NET Core Empty** template, a minimal app with just `Program.cs`, and it's the one this course uses. Don't confuse it with `webapi` (**ASP.NET Core Web API**), which adds Swagger and a sample weather endpoint.

## C# Dev Kit commands

Because C# Dev Kit is installed, many tasks can be done from the VS Code Command Palette (`Cmd+Shift+P` on macOS, `Ctrl+Shift+P` on Windows/Linux). Type `.NET:` to see all options.

> The `>` prefix is what tells VS Code to search commands. `Cmd+Shift+P` adds it automatically. If you open Quick Open with `Cmd+P` (`Ctrl+P`) instead, which searches files, type `>` first to switch to commands.

Some common commands:

| Command | What it does |
| --- | --- |
| `.NET: New Project...` | Creates a new project from a template (like `dotnet new`) |
| `.NET: Open Solution` | Opens an existing solution |
| `.NET: Build` | Builds the solution |
| `.NET: Clean` | Removes build outputs |

## Getting started

```bash
# Check the SDK
dotnet --version   # should be 8.x

# Restore and run (once the project is created)
dotnet restore
dotnet run
```

## Credits

All course content and teaching by [Julio Casal](https://www.youtube.com/@juliocasal). This repo is my personal follow-along implementation.
