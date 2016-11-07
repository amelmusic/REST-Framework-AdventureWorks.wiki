# REST-Framework
### Aim of this framework is to provide patterns and practices backed up by T4 and PostSharp in order to simplify development. It is designed in a way to include best practices out-of-the-box and at the same time speed up development by automating code generation.

Code generation is implemented using T4 and unlike tools like LightSwitch and Apex which are very hard to extend, this framework provides you with T4 scripts that you can change/extend any way you like. 
Since not everything can be generated, framework will only generate code when you need it and therefore gives you lot of flexibility. In a nutshell, instead of writing hundreds lines of code you simply annotate your model with attributes where it's suitable.

Download [AdventureWorks2014](https://msftdbprodsamples.codeplex.com/downloads/get/880661) DB and set connectionString in your web.config so that it's easier to go through these examples.

In this example we will go through common scenarios you find in enterprise systems:
- [Simplified DDD with REST in mind](https://github.com/amelmusic/REST-Framework-AdventureWorks/wiki/Simplified-DDD-with-REST-in-mind)
- Plugin style architecture
- [Simple codetables](https://github.com/amelmusic/REST-Framework-AdventureWorks/wiki/Simple-codetables)
- [Classic CRUD services](https://github.com/amelmusic/REST-Framework-AdventureWorks/wiki/Classic-CRUD-services)
- [Subresources and aggregations](https://github.com/amelmusic/REST-Framework-AdventureWorks/wiki/Subresources-and-aggregations)
- [State machines](https://github.com/amelmusic/REST-Framework-AdventureWorks/wiki/State-machines)
- REST API
- Security