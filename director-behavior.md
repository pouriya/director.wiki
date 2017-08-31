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
**InitArgument**: It can be anything in any type, **Director** will pass this to  
`CallbackModule:init/1`.  
**RegisterName**: Name for registering director.  
```erlang
-type register_name() :: {'local', atom()}
                       | {'global', atom()}
                       | {'via', module(), term()}.
```
**StartOpts**:
```erlang
-type start_options() :: [start_option()] | [].
-type  start_option() :: debug_option()
                       | spawn_options()
                       | timeout_option()
                       | table_type_option()
                       log_validate_fun_option().
-type   debug_option() :: {'debug'
                          ,['trace' 
                           |'log' 
                           |'statistics'
                           |'debug'] 
                          |[]}.
-type   spawn_options() :: {'spawn_opt', proc_lib:spawn_option()}.
-type   timeout_option() :: {'timeout', timeout()}.
-type   table_type_option() :: {'table_type', table_type()}.
-type    table_type() :: 'list' | 'ets'.
-type   log_validate_fun_option() :: {'log_validate_fun', log_validate_fun()}.
-type    log_validate_fun() :: fun((Id:: '$director' | term()
                                   ,Type:: {'info', 'start'}
                                         | {'warning', term()}
                                         | {'error', term()}) ->
                                      log_mode()).
-type     log_mode() :: 'short' | 'long' | 'none'.
```
--------------------------------------------------------------------------------
By default director calls standard `error_logger` for starting children, crashing children, receiving unexpected messages or calls and terminating itself with short description. If you specify `validate_log_fun` option, your fun will be called for every `error_logger` call and should return one of `short`, `long` and `none`. your fun can has following clauses:
```erlang

% When director itself receives unknown message
log_validate('$director', {warning,receive_unexpected_message}) ->
    short; % default
% When director itself receives unknown call
log_validate('$director', {warning,receive_unexpected_call}) ->
    short; % default
% When director itself is terminating with reason Reason
log_validate('$director', {error, Reason}) ->
    short; % default, just prints its reason and state, if you want director prints its children, return long
% When director starts a child with id Id
log_validate(Id, {info, start}) ->
    short; % default
% When director's child with id Id crashed with reason Reason
validate_log(Id, {error, Reason}) ->
    short. % default
```
## init/1
You should export it and it should return:
```erlang
-type init_return() :: {ok, childspecs()}
                     | {ok, childspecs(), default_childspec()}
                     | {stop, term()}
                     | ignore.
-type  childspecs() :: [] | [childspec()].
-type   childspec() :: #{id => id()      
                        ,start => start()
                        ,plan => plan()
                        ,count => count()
                        ,terminate_timeout => terminate_timeout()
                        ,type => type()
                        ,modules => modules()
                        ,append => append()}.

%% 'id' is mandatory and can be any Erlang term
-type    id() :: term().

%% 'start' is optional only if you specified start in default childspec and 
%% defined 'append' to 'true', otherwise it's mandatory
-type    start() :: {module(), function()} % default Args is []
                | mfa().


%% Plan is an empty list or a list of plan elements.
%% Director after every crash checks an element of this list in order to do 
%%  specific action for crash.
%% Possible elements for plan list:
%% restart:
%%  Director restarts child.
%%
%% {restart, Int :: non_neg_integer()}:
%%  Director restarts child after spending Int milliseconds.
%% 
%% stop: 
%%  Director will crash with crash reason of child process.
%%
%% {stop, Reason :: any()}: 
%%  Director exactly will crash with reason Reason.
%%
%% wait: 
%%  Director will not restart process, But you can restart it using 
%%   director:restart_child/2 and you can use supervisor:restart_child/2 too.
%%
%% delete:
%%  Director deletes child from its children.
%%
%% fun/2: director will execute fun with 2 arguments.
%%  First argument is crash reason for process and second argument is restart 
%%   count for process. Fun should return one of previous terms.
%%
%% Default plan is:
%% [fun
%%      (normal, _RestartCount) ->
%%          delete;
%%      (shutdown, _RestartCount) ->
%%          delete;
%%      ({shutdown, _Reason}, _RestartCount) ->
%%          delete;
%%      (_Reason, _RestartCount) ->
%%          restart
%%  end]
-type    plan() :: [plan_element()] | [].
-type     plan_element() :: 'restart'
                          | {'restart', pos_integer()}
                          | 'wait'
                          | 'stop'
                          | 'delete'
                          | {'stop', Reason::term()}
                          | fun((Reason::term()
                                ,RestartCount::pos_integer()) ->
                                    'restart'
                                  | {'restart', pos_integer()}
                                  | 'wait'
                                  | 'stop'
                                  | 'delete'
                                  | {'stop', Reason::term()}).

%% How much time you want to run plan?
%% Default value is 1.
%% What if i want to restart my process 500 times?
%%  Do i need a list with 500 'restart's?
%%  No, I just need plan ['restart'] and 'count' 500 :)
-type    count() :: 'infinity' | non_neg_integer().

%% How much time director should wait for process termination?
%% 0 means brutal kill and director will kill your process using 
%%  erlang:exit(YourProcess, kill).
%% For workers default value is 1000 milliseconds and for supervisors default 
%%  value is 'infinity'.
-type    terminate_timeout() :: 'infinity' | non_neg_integer().

%% default is 'worker'
-type    type() :: 'worker' | 'supervisor'.

%% Default is first element of 'start' (child start module)
-type    modules() :: [module()] | 'dynamic'.

%% Default value is 'false'
%% When you specified default childspec and define 'append' to 'true', some 
%%  values of your childspec will add to some values of default childspec:
%% What values:
%% Your Args will add to Args of default childspec.
%% If 'terminate_timeout's are in integer type, they will sum with each other.
%% If 'count's are in integer type, they will sum with each other.
%% Your plan list will add to plan list of default childspec.
%% If 'modules's are in list type, they will sum with each other.
-type    append() :: boolean().

%% It's like 'childspec/0' type, but it has not 'id' and 'append' keys.
-type  default_childspec() :: #{start => start()
                               ,plan => plan()
                               ,count => count()
                               ,terminate_timeout => terminate_timeout()
                               ,type => type()
                               ,modules => modules()}.