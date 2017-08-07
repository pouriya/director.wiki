## Get source
```sh
$ git clone --branch 17.8.7 https://github.com/Pouriya-Jahanbakhsh/director.git
```


## Get compiled
From [Release 17.8.7](https://github.com/Pouriya-Jahanbakhsh/director/releases/tag/17.8.7) Download **director-17.8.7.tar.gz**



## Compile
```sh
$ rebar compile
```
or
```sh
$ rebar3 compile
```


## Use as dependency
##### Rebar3
Put this in deps in rebar.config:
```erlang
{director, "17.8.7"}
```

##### Rebar
Put this in deps in rebar.config:
```erlang
{director, ".*", {git, "https://github.com/Pouriya-Jahanbakhsh/sockerl.git", {tag, "17.8.7"}}}
```

##### Mix
Put this in deps in mix.exs:
```elixir
{:director, "~> 17.8.7"}
```