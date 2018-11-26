# Additional Tools you can build from source
**Make sure you do this first:** all of the applications here require npm (the Node Package Manager), and Python.
Make sure you have both of them installed and available from the command line. This is just a precaution; the CMDT machines should all have these tools installed. If not, try another lab location in the faculty.
**How to check:**

Use the command prompt. Type the following commands and check that you get the following responses: 
```
H:\>npm -v
5.6.0
```

```
H:\>python --version
Python 3.6.2
```

## Evolus Pencil
Evolus Pencil is a prototyping and wireframing tool, which is ridiculously easy to use, and which exports your wireframes to html - so you can show them off, on GitHub Pages. It's simpler to master than AxureRP, and gives you results in half the time. 
### Building Evolus Pencil from source

1. Using GitHub desktop, clone the [Pencil repo](https://github.com/evolus/pencil) to your H:\ drive.
1. In a cmd.exe (Command Prompt) window, go to the directory you cloned to.
1. Type the command `npm install`. This will cause the Node Package Manager to download all the project dependencies listed in its `package.json` file.
1. This should complete without errors (some warnings are OK)
1. Type the command `npm start`.
1. Evolus Pencil should start, just as if you had installed it.


## OmniDB
[OmniDB](https://omnidb.org/en/) is a full featured Postgres database tool, which can be used from the browser. You can use this tool to connect to an empty database, and build it completely from scratch, using a nice GUI, rather than PSQL. Once done, you can export the whole thing or just its schema. Point is; it gets you moving quickly on getting you database up and running.






