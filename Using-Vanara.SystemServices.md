## Monitoring Registry Changes
```cs
// Create a new monitor instances with the key you wish to monitor
var monitor = new RegistryEventMonitor { RegistryKeyName = @"HKEY_CURRENT_USER\Software\Vanara", IncludeSubKeys = true };
// Setup event handlers for the changes you want to see
monitor.ValueChanged += (s, e) => { /* Perform your action here for when a value changes -- changed key name in 'e.RegistryKeyName' */ };
monitor.SubkeyChanged += (s, e) => { /* Perform your action here for when a subkey changes -- changed key in 'e.RegistryKeyName' */ };
// Start watching the specified registry key
monitor.EnableRaisingEvents = true;


// When you're done watching the registry...
monitor.EnableRaisingEvents = false;
monitor.Dispose();
```

... more to come!