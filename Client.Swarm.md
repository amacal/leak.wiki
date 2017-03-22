**SwarmClient** is the class which allows you to collaborate with the entire swarm.

The following code demonstrates the simplest usage.
```csharp
string tracker = "http://bttracker.debian.org:6969/announce";
FileHash hash = FileHash.Parse("883c6f02fc46188ac17ea49c13c3e9d97413a5a2");

SwarmClient.Download("d:\\leak", hash, tracker);
```