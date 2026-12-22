# To-Do List

A calendar-based task manager built with ASP.NET and React. Create tasks, edit their details and delete completed items. The calendar groups tasks by day and sorts them by priority.

## Screenshots

![1](https://github.com/Kelladdz/to-do-list/blob/master/images/1.png)
![2](https://github.com/Kelladdz/to-do-list/blob/master/images/2.png)
![3](https://github.com/Kelladdz/to-do-list/blob/master/images/3.png)
![4](https://github.com/Kelladdz/to-do-list/blob/master/images/4.png)
![5](https://github.com/Kelladdz/to-do-list/blob/master/images/5.png)

## Technology

- **API** — ASP.NET Core 7 and Entity Framework Core 7 with SQL Server
- **Client** — React 18, React Bootstrap, Axios and Vite

## Run locally

Clone the repository and open two terminals. Use the directory containing the API project file for the first terminal and the directory containing the React app’s `package.json` for the second.

### API

Configure the development database connection, then run the following commands with the .NET 7 SDK.

```sh
dotnet build
dotnet run
```

### React client

```sh
npm install
npm run dev
```

Open the URL printed by Vite. If the calendar cannot load tasks, check that the client’s API address matches the URL printed by the ASP.NET host.
