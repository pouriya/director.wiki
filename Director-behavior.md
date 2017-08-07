**Director** needs a callback module (like OTP/supervisor).  
In callback module you should define function `init/1`.  
You can start linked or stand-alone **Director** using:
```erlang
%% Linked
director:start_link(CallbackModule, InitArgument).
director:start_link(RegisterName, CallbackModule, InitArgument).
director:start_link(CallbackModule, InitArgument, StartOpts).
director:start_link(RegisterName, CallbackModule, InitArgument, StartOpts).

%% Stand-alone
director:start(CallbackModule, InitArgument).
director:start(RegisterName, CallbackModule, InitArgument).
director:start(CallbackModule, InitArgument, StartOpts).
director:start(RegisterName, CallbackModule, InitArgument, StartOpts).
```

**CallbackModule**: It's your callback module.
**InitArgument**: It can be anything in any type, **Director** will pass this to `CallbackModule:init/1`.  
**RegisterName**: Name for registering director.  
```erlang
-type register_name() :: {'local', atom()}
                       | {'global', atom()}
                       | {'via', module(), term()}.
```
**StartOpts**:
```erlang
-type start_options() :: [start_option()] | [].
-type  start_option() :: debug() | spawn_options() | timeout_option().
-type   debug() :: {'debug'
                   ,['trace' | 'log' | 'statistics' | 'debug'] | []}.
-type   spawn_options() :: {'spawn_opt', proc_lib:spawn_option()}.
-type   timeout_option() :: {'timeout', timeout()}.
```
