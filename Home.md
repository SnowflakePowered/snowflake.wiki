![Snowflake](https://raw.githubusercontent.com/SnowflakePowered/snowflake/master/branding/Snowflake-Banner-Katakana-256.png) 
=========

**Build Status**

|<img src="https://cloud.githubusercontent.com/assets/1000503/13551021/797655f6-e2f9-11e5-8aea-a5caad2aeef8.png" width=25 alt="appveyor">|<img src="https://cloud.githubusercontent.com/assets/1000503/13550984/6042f432-e2f8-11e5-95cf-72fb4134c56d.png" width=25 alt="travis">|<img src="https://cloud.githubusercontent.com/assets/1000503/13551072/5f605ea8-e2fb-11e5-8641-d5efac977ead.png" width=25 alt="codecov">|<img src="https://cloud.githubusercontent.com/assets/1000503/13551053/7d735de2-e2fa-11e5-8a09-c42dcc27e917.png" width=25 alt="license">|
|-----|-----|-----|-----|
|[![Windows Build status](https://ci.appveyor.com/api/projects/status/mhei9fdtja5j04kk?svg=true)](https://ci.appveyor.com/project/RonnChyran/snowflake)|[![Travis](https://img.shields.io/travis/SnowflakePowered/snowflake.svg)](https://travis-ci.org/SnowflakePowered/snowflake)| [![Codecov](https://img.shields.io/codecov/c/github/SnowflakePowered/snowflake.svg)](https://codecov.io/github/SnowflakePowered/snowflake?ref=master)|[![License](https://img.shields.io/badge/license-apache%202.0-blue.svg?style=flat)](https://github.com/SnowflakePowered/snowflake/blob/master/LICENSE)|

**Latest Version**

|<img src="https://cloud.githubusercontent.com/assets/1000503/13551043/3b0ac2f6-e2fa-11e5-886b-f6dfdc0ba6f9.png" width=25>|<img src="https://cloud.githubusercontent.com/assets/1000503/13551114/29c1f598-e2fd-11e5-8ad5-b2fa3a44e5ab.png" height=25>|
|--------------|--------|
|[![MyGetFeed](https://img.shields.io/myget/snowflake-nightly/vpre/Snowflake.API.svg?style=flat)](https://www.myget.org/gallery/snowflake-nightly)|[![NuGet version](https://badge.fury.io/nu/Snowflake.svg)](https://www.nuget.org/packages/Snowflake)|

## Roadmap

**C# API Features**
 - [x] Implement Dapper in database access 
 - [ ] Reflection-based Emulator Configuration API
 - [ ] Generic ConfigurationFlagStore
 - [ ] Plugin-based Controller Enumeration
 - [ ] Implement PluginConfiguration with a SimpleKeyValueStore
 - [ ] Smarter AJAX/IPC framework?
 - [ ] Add-in plugins as submodules

Every single one of these to-do-lists except for adding in submodules will probably break existing API. Once they have been completed, the API will be promoted to 1.0.0-alpha and locked in for good.

**Backend and Emulator Features**
 - [ ] Squirrel updating for core assemblies and emulators 
 - [ ] Implement more emulators (After C# API Features is completed, most of them have to do with the confusing Emulator Configuration subsystem.)
 - [ ] Improved MAME and DOSBOX support
 - [ ] OpenVGDB scrapers
 - [ ] LaunchBox Metadata.xml support (do we want to read this into an awagame-like database)
 - [ ] awagame database support (build a new one with game-only TOSECs, Redump, and No-Intro dats)
 - [ ] ZIP file support when launching and running games

**Frontend Features**
 - [ ] Rewrite JSON API to use ES7 async/await with Babel instead of CoffeeScript.
 - [ ] Expose package manager to JavaScript.
 - [ ] Design a **framework-less** bootstrap that can be used to handle package management and theme bootstrapping from electron (Needs to inject base Snowball JavaScript)
 - [ ] Rewrite the frontend to use Polymer 1.0, [@PolymerElements/iron-list#168](https://github.com/PolymerElements/iron-list/pull/168 seems promising.) (Should improve performance a lot!)
 - [ ] Redesign the frontend to be more user-friendly.

After Squirrel updating has been implemented and the HTML frontend is _usable_, we will be able to approach Alpha.

**Documentation and Testing**
 - [ ] Redesign logo and typemark to be cleaner 
 - [ ] Write tests and attempt to get coverage back to 60-70% covered
 - [ ] Write comprehensive documents on how to get started writing themes for Snowflake
 - [ ] Write comprehensive API documentation on how Snowflake's internals function

**Future Plans**
 - [ ] Cloud saves backup.
 - [ ] Screenshots sharing and social features.
 - [ ] Cross-frontend cloud features
 - [ ] Linux support (Currently builds on Mono, but System.Data.Sqlite is not being co-operative when testing)
 - [ ] CoreCLR support (May require rewrite fork with integrated plugins, depends if MEF gets ported to .NET CORE)
 - [ ] C++/CLR access to libRetro (Might be worth rewriting, too large of a job here, see [@teamphoenix/Phoenix](https://github.com/team-phoenix/Phoenix)