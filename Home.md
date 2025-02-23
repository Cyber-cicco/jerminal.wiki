# Introduction

Jerminal is a pipeline framework for building and executing workflow processes with features like:

* Stage-based execution

* Error recovery and retries

* Directory management

* Diagnostic logging

* Parallel execution

* Post-execution hooks

# Getting started

Jerminal is a library, so you should import it in your project in order to use it.

## Prerequisites

You must have go 1.23.3 or later installed on your environment.

To do so, go check the [go installation docs](https://go.dev/doc/install).

Your GOPATH environment variable must be defined.

## Setup

```bash
go get github.com/Cyber-cicco/jerminal
```

Once it is done, you should be able to start using the library to create your pipelines and setup your server.

Also, at the root of your project, there must be two mandatory files.

These files are as follows :

* `resources/agents.json`
* `resources/jerminal.json`

You should be able to copy paste them from the git repository and have it with good defaults.

You should also be able to use the CLI in order to setup the project correctly.
You should also be able to use the CLI in order to setup the project correctly.

To do so, you can  

```bash
go install github.com/Cyber-cicco/jerminal/internal/cmd/jerminal@latest
```
and then use 

```bash
jerminal -gen github.com/myname/mypipeline
```
This will set up the go module and create all the config files that you need in order to start up the jerminal app.

## Your first program

For your first program, you can just copy paste the following code in `main.go`

```go
package main

import (
	. "github.com/Cyber-cicco/jerminal/pipeline"
)

func main() {
    // Create your pipeline
 	pipeline, _ := SetPipeline("hello-world",
        // Assign any agent to it
		AnyAgent(),
		Stages("greeting",
			Stage("main_greeting",
                // Echo hello world in standard output
				SH("echo", "Hello World!"),
			),
		),
	)

    // Create a new server
    s := server.New()
    // Add your first pipeline to the server
	s.SetPipelines(p1)
    // Listen for github hooks
	s.ListenGithubHooks(8002)

}
```

It should compile. This both sets up a Unix socket server other programs can interact with, and an HTTP server waiting to receive github hooks payload on port 8002 of your server. More details will be given in other sections of the documentation