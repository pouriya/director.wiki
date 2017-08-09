
Write your worker (process which should do something and may be crash, etc.
```erlang
-module(bar).
%-behaviour(gen_server).
-export([start_link/0
        ,init/1
        ,terminate/2]). %% i am not going to use handle_call, handle_cast ,etc.


start_link() ->
    gen_server:start_link(?MODULE, undefined, []).

init(_GenServerInitArg) ->
    {ok, state}.

terminate(_Reason, _State) ->
    ok.
```
Write your process supervisor.  
```erlang
-module(foo).
-behaviour(director).
-export([start_link/0
        ,init/1]).

start_link() ->
    director:start_link({local, foo_sup}, ?MODULE, null, [{debug, [trace]}]).

init(_InitArg) ->
    Childspec = #{id => bar_id
                 ,plan => [restart, {restart, 5000}, wait]
                 ,start => {bar,start_link}
                 ,count => 2
                 ,terminate_timeout => 2000},
    DefaultChildspec = #{start => {bar, start_link}
                        ,terminate_timeout => 1000
                        ,plan => [restart]
                        ,count => 5},
    {ok, [Childspec], DefaultChildspec}.
```
In `start_link/0` we called `director:start_link/4` with registered name `foo_sup`, callback module `foo` (`?MODULE), init argument `null` and start options `[{debug, [trace]}]`.  

Compile files and go to the Erlang shell:
```erlang
Erlang/OTP 19 [erts-8.3] [source-d5c06c6] [64-bit] [smp:8:8] [async-threads:0] 
[hipe] [kernel-poll:false]

Eshell V8.3  (abort with ^G)
%% If you want to know more about director's debugging, start sasl application
%% application:start(sasl).
1> foo:start_link().
{ok,<0.106.0>}
 
2> director:count_children(foo_sup).
%% This is just because {debug, [trace]}
*DBG* director "foo_sup" got request "count_children" from "<0.103.0>" with tag "#Ref<0.0.1.764>" 
*DBG* director "foo_sup" sent "[{specs,1},
                                {active,1},
                                {supervisors,0},
                                {workers,1}]" to "<0.103.0>"
[{specs,1},{active,1},{supervisors,0},{workers,1}]

3> director:count_children(foo_sup) == supervisor:count_children(foo_sup).
%% some debug lines
true

4> director:which_children(foo_sup).                                      
*DBG* director "foo_sup" got request "which_children" from "<0.103.0>" with tag "#Ref<0.0.1.782>" 
*DBG* director "foo_sup" sent "[{bar_id,<0.107.0>,worker,[bar]}]" to "<0.103.0>" 
[{bar_id,<0.107.0>,worker,[bar]}]
 
5> director:which_children(foo_sup) == supervisor:which_children(foo_sup).
%% some debug lines
true

6> director:get_childspec(foo_sup, bar_id).
*DBG* director "foo_sup" got request "{get_childspec,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.801>" 
*DBG* director "foo_sup" sent "{ok,#{append => false,count => 2,id => bar_id,
                                     modules => [bar],
                                     plan => [restart,{restart,5000},wait],
                                     start => {bar,start_link,[]},
                                     terminate_timeout => 2000,
                                     type => worker}}" to "<0.103.0>"
{ok,#{append => false,count => 2,id => bar_id,
      modules => [bar],
      plan => [restart,{restart,5000},wait],
      start => {bar,start_link,[]},
      terminate_timeout => 2000,type => worker}}
 
%% Get childspec of child which has id bar_id
7> director:get_childspec(foo_sup, bar_id) == supervisor:get_childspec(foo_sup, bar_id).
%% some debug lines
true

%% Get all running pids with their id
8> director:get_pids(foo_sup).                                                  
*DBG* director "foo_sup" got request "get_pids" from "<0.103.0>" with tag "#Ref<0.0.1.821>" 
*DBG* director "foo_sup" sent "[{bar_id,<0.107.0>}]" to "<0.103.0>"
[{bar_id,<0.107.0>}]

%% Get pid of bar_id
9> director:get_pid(foo_sup, bar_id).
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.831>" 
*DBG* director "foo_sup" sent "{ok,<0.107.0>}" to "<0.103.0>"
{ok,<0.107.0>}

%% Make a fun for getting pid of bar_id and sending exit signal to it.
10> KillBar = 
    fun(Reason) -> 
        {ok,Pid} = director:get_pid(foo_sup, bar_id),
        erlang:exit(Pid, Reason),
        ok
    end.
#Fun<erl_eval.6.118419387>
%% According to our plan [restart, {restart, 5000}, wait], first time it should
%%  be restarted.
11> KillBar(kill).
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.844>" 
*DBG* director "foo_sup" sent "{ok,<0.107.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got exit signal for pid "<0.107.0>" with reason "killed"
*DBG* director "foo_sup" is running plan "restart" for id "bar_id"
ok

%% Check its pid
12> director:get_pid(foo_sup, bar_id).                                          
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.853>" 
*DBG* director "foo_sup" sent "{ok,<0.121.0>}" to "<0.103.0>"
{ok,<0.121.0>} 
%% pid changed, then child restarted
%% If you started sasl application, you should saw its debug output about restarting.

%% According to our plan, in second crash it should be restarted after 5000 milliseconds
13> KillBar(kill).                    
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.861>" 
*DBG* director "foo_sup" sent "{ok,<0.121.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got exit signal for pid "<0.121.0>" with reason "killed"
*DBG* director "foo_sup" is running plan "{restart,5000}" for id "bar_id"
ok

%% Check its pid before spending time
14> director:get_pid(foo_sup, bar_id).
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.871>" 
*DBG* director "foo_sup" sent "{error,restarting}" to "<0.103.0>"
{error,restarting}

%% After 5000 milliseconds
*DBG* director "foo_sup" got restart event for child-id "bar_id" with timer reference "#Ref<0.0.1.870>"

%% Check its pid
15> director:get_pid(foo_sup, bar_id).
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.873>" 
*DBG* director "foo_sup" sent "{ok,<0.125.0>}" to "<0.103.0>"
{ok,<0.125.0>} %% Restarted again

%% According to our plan, in third crash it should be wait for calling it 
%% for restart
16> KillBar(kill).                    
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.879>" 
*DBG* director "foo_sup" sent "{ok,<0.125.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got exit signal for pid "<0.125.0>" with reason "killed"
*DBG* director "foo_sup" is running plan "wait" for id "bar_id"
ok

%% Check its pid
17> director:get_pid(foo_sup, bar_id).
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.888>" 
*DBG* director "foo_sup" sent "{error,undefined}" to "<0.103.0>"
{error,undefined}

%% Restart it
18> director:restart_child(foo_sup, bar_id). %% You can use supervisor:restart_child/2 too
*DBG* director "foo_sup" got request "{restart_child,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.896>" 
*DBG* director "foo_sup" sent "{ok,<0.128.0>}" to "<0.103.0>"
{ok,<0.128.0>}

%% Check its pid
19> director:get_pid(foo_sup, bar_id).      
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.903>" 
*DBG* director "foo_sup" sent "{ok,<0.128.0>}" to "<0.103.0>"
{ok,<0.128.0>}

%% We are going to change its plan dynamically
%% Get its plan
20> director:get_plan(foo_sup, bar_id).
*DBG* director "foo_sup" got request "{get_plan,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.911>" 
*DBG* director "foo_sup" sent "{ok,[restart,{restart,5000},wait]}" to "<0.103.0>"
{ok,[restart,{restart,5000},wait]}

21> director:get_count(foo_sup, bar_id). 
*DBG* director "foo_sup" got request "{get_count,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.918>" 
*DBG* director "foo_sup" sent "{ok,2}" to "<0.103.0>"
{ok,2}

%% In this plan if child crashed with reason 'oops', will deleted from director
%% If its crash count is odd, it will restarted after 3000 milliseconds and 
%% otherwise it will be restarted.
22> Plan = [fun(oops, _RestartCount) -> 
22>                delete;
22>            (_Reason, RestartCount) when RestartCount rem 2 == 0 ->
22>                restart;
22>            (_Reason, _RestartCount) ->
22>                {restart, 3000}
22>         end].
[#Fun<erl_eval.12.118419387>]

23> director:change_plan(foo_sup, bar_id, Plan).
*DBG* director "foo_sup" got request "{change_plan,bar_id,
                                       [#Fun<erl_eval.12.118419387>]}" from "<0.103.0>" with tag "#Ref<0.0.1.933>" 
*DBG* director "foo_sup" sent "ok" to "<0.103.0>"
ok
 
24> director:get_plan(foo_sup, bar_id).                               
*DBG* director "foo_sup" got request "{get_plan,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.940>" 
*DBG* director "foo_sup" sent "{ok,[#Fun<erl_eval.12.118419387>]}" to "<0.103.0>"
{ok,[#Fun<erl_eval.12.118419387>]}

25> director:change_count(foo_sup, bar_id, infinity).
*DBG* director "foo_sup" got request "{change_count,bar_id,infinity}" from "<0.103.0>" with tag "#Ref<0.0.1.948>" 
*DBG* director "foo_sup" sent "ok" to "<0.103.0>"
ok

26> director:get_count(foo_sup, bar_id).                              
*DBG* director "foo_sup" got request "{get_count,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.955>" 
*DBG* director "foo_sup" sent "{ok,infinity}" to "<0.103.0>"
{ok,infinity}

%% Crash count is 0 
27> KillBar(kill).                                   
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.962>" 
*DBG* director "foo_sup" sent "{ok,<0.128.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got exit signal for pid "<0.128.0>" with reason "killed"
*DBG* director "foo_sup" is running plan "restart" for id "bar_id"
ok

%% Crash count is 1
28> KillBar(kill).
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.971>" 
*DBG* director "foo_sup" sent "{ok,<0.141.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got exit signal for pid "<0.141.0>" with reason "killed"
*DBG* director "foo_sup" is running plan "{restart,3000}" for id "bar_id"
ok

%% After 3000 milliseconds
*DBG* director "foo_sup" got restart event for child-id "bar_id" with timer reference "#Ref<0.0.1.980>"

%% Crash count is 2
29> KillBar(kill).
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.982>" 
*DBG* director "foo_sup" sent "{ok,<0.143.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got exit signal for pid "<0.143.0>" with reason "killed"
*DBG* director "foo_sup" is running plan "restart" for id "bar_id"
ok

%% Crash count is 3
30> KillBar(shutdown).
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.998>" 
*DBG* director "foo_sup" sent "{ok,<0.145.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got exit signal for pid "<0.145.0>" with reason "shutdown"
*DBG* director "foo_sup" is running plan "{restart,3000}" for id "bar_id"
ok
 
*DBG* director "foo_sup" got restart event for child-id "bar_id" with timer reference "#Ref<0.0.1.1007>"

%% According to our plan, if process crashed with reason 'oops'
%% it should be deleted from directror.
31> KillBar(oops).    
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.1009>" 
*DBG* director "foo_sup" sent "{ok,<0.148.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got exit signal for pid "<0.148.0>" with reason "oops"
*DBG* director "foo_sup" is running plan "delete" for id "bar_id"
ok

32> director:which_children(foo_sup).
*DBG* director "foo_sup" got request "which_children" from "<0.103.0>" with tag "#Ref<0.0.1.1020>" 
*DBG* director "foo_sup" sent "[]" to "<0.103.0>"
[]
 
33> director:get_pid(foo_sup, bar_id). 
*DBG* director "foo_sup" got request "{get_pid,bar_id}" from "<0.103.0>" with tag "#Ref<0.0.1.1029>" 
*DBG* director "foo_sup" sent "{error,not_found}" to "<0.103.0>"
{error,not_found}

%% We had default childspec with some default values
%% Lets start some children from default childspec
34> director:start_child(foo_sup, #{id => 1, append => true}).
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 1}}" from "<0.103.0>" with tag "#Ref<0.0.1.1037>" 
*DBG* director "foo_sup" sent "{ok,<0.154.0>}" to "<0.103.0>"
{ok,<0.154.0>}

%% Start 9 more children
35> [director:start_child(foo_sup, #{id => Int, append => true}) || Int <- lists:seq(2, 10)].
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 2}}" from "<0.103.0>" with tag "#Ref<0.0.1.1044>" 
*DBG* director "foo_sup" sent "{ok,<0.156.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 3}}" from "<0.103.0>" with tag "#Ref<0.0.1.1047>" 
*DBG* director "foo_sup" sent "{ok,<0.157.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 4}}" from "<0.103.0>" with tag "#Ref<0.0.1.1050>" 
*DBG* director "foo_sup" sent "{ok,<0.158.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 5}}" from "<0.103.0>" with tag "#Ref<0.0.1.1053>" 
*DBG* director "foo_sup" sent "{ok,<0.159.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 6}}" from "<0.103.0>" with tag "#Ref<0.0.1.1056>" 
*DBG* director "foo_sup" sent "{ok,<0.160.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 7}}" from "<0.103.0>" with tag "#Ref<0.0.1.1059>" 
*DBG* director "foo_sup" sent "{ok,<0.161.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 8}}" from "<0.103.0>" with tag "#Ref<0.0.1.1062>" 
*DBG* director "foo_sup" sent "{ok,<0.162.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 9}}" from "<0.103.0>" with tag "#Ref<0.0.1.1065>" 
*DBG* director "foo_sup" sent "{ok,<0.163.0>}" to "<0.103.0>"
*DBG* director "foo_sup" got request "{start_child,#{append => true,id => 10}}" from "<0.103.0>" with tag "#Ref<0.0.1.1068>" 
*DBG* director "foo_sup" sent "{ok,<0.164.0>}" to "<0.103.0>"
[{ok,<0.156.0>},
 {ok,<0.157.0>},
 {ok,<0.158.0>},
 {ok,<0.159.0>},
 {ok,<0.160.0>},
 {ok,<0.161.0>},
 {ok,<0.162.0>},
 {ok,<0.163.0>},
 {ok,<0.164.0>}]

36> director:get_pids(foo_sup).                                                 
*DBG* director "foo_sup" got request "get_pids" from "<0.103.0>" with tag "#Ref<0.0.1.1075>" 
*DBG* director "foo_sup" sent "[{8,<0.162.0>},
                                {1,<0.154.0>},
                                {7,<0.161.0>},
                                {3,<0.157.0>},
                                {10,<0.164.0>},
                                {9,<0.163.0>},
                                {4,<0.158.0>},
                                {6,<0.160.0>},
                                {2,<0.156.0>},
                                {5,<0.159.0>}]" to "<0.103.0>"
[{8,<0.162.0>},
 {1,<0.154.0>},
 {7,<0.161.0>},
 {3,<0.157.0>},
 {10,<0.164.0>},
 {9,<0.163.0>},
 {4,<0.158.0>},
 {6,<0.160.0>},
 {2,<0.156.0>},
 {5,<0.159.0>}]

37> director:which_children(foo_sup).                                           
*DBG* director "foo_sup" got request "which_children" from "<0.103.0>" with tag "#Ref<0.0.1.1083>" 
*DBG* director "foo_sup" sent "[{8,<0.162.0>,worker,[bar]},
                                {1,<0.154.0>,worker,[bar]},
                                {7,<0.161.0>,worker,[bar]},
                                {3,<0.157.0>,worker,[bar]},
                                {10,<0.164.0>,worker,[bar]},
                                {9,<0.163.0>,worker,[bar]},
                                {4,<0.158.0>,worker,[bar]},
                                {6,<0.160.0>,worker,[bar]},
                                {2,<0.156.0>,worker,[bar]},
                                {5,<0.159.0>,worker,[bar]}]" to "<0.103.0>"
[{8,<0.162.0>,worker,[bar]},
 {1,<0.154.0>,worker,[bar]},
 {7,<0.161.0>,worker,[bar]},
 {3,<0.157.0>,worker,[bar]},
 {10,<0.164.0>,worker,[bar]},
 {9,<0.163.0>,worker,[bar]},
 {4,<0.158.0>,worker,[bar]},
 {6,<0.160.0>,worker,[bar]},
 {2,<0.156.0>,worker,[bar]},
 {5,<0.159.0>,worker,[bar]}]

%% Default plan is [fun director:default_plan_element_fun/2]
%% our default childspec plan is [restart]
%% So our plan is [restart] ++ [fun director:default_plan_element_fun/2] or 
%% [restart, fun director:default_plan_element_fun/2]
38> director:get_plan(foo_sup, 3).
*DBG* director "foo_sup" got request "{get_plan,3}" from "<0.103.0>" with tag "#Ref<0.0.1.1095>" 
*DBG* director "foo_sup" sent "{ok,[restart,
                                    #Fun<director.default_plan_element_fun.2>]}" to "<0.103.0>"
{ok,[restart,#Fun<director.default_plan_element_fun.2>]}

39> director:get_childspec(foo_sup, 3). 
*DBG* director "foo_sup" got request "{get_childspec,3}" from "<0.103.0>" with tag "#Ref<0.0.1.1102>" 
*DBG* director "foo_sup" sent "{ok,#{append => true,count => 6,id => 3,
                                     modules => [bar],
                                     plan =>
                                         [restart,
                                          #Fun<director.default_plan_element_fun.2>],
                                     start => {bar,start_link,[]},
                                     terminate_timeout => 2000,
                                     type => worker}}" to "<0.103.0>"
{ok,#{append => true,
      count => 6, %% 1 is default and 5 was in our default childspec
      id => 3,
      modules => [bar],
      plan => [restart,#Fun<director.default_plan_element_fun.2>],
      start => {bar,start_link,[]},
      terminate_timeout => 2000, %% 1000 is default for workers and 
                                 %% 1000 was in our default childspec
      type => worker}}
```


