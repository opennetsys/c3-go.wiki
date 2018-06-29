## Package Implementation
All packages should define an interface and at least one implementation of that interface. Types should be in a separate file or optionally a subdirectory.

All service properties should be private and all interfaces should include a `function (s Service) Props() Props { return s.props }` method that returns the service's properties.

```
project
│   README.md
│   main.go    
│
└───pkg
│   │
│   └───foo
│   │   │   interface.go
│   │   │   types.go
│   │   │   service.go
│   │
│   └───bar
│       │   interface.go
│       │
│       └───types
│       │   │   types.go
│       │ 
│       └───implementation1
│       │   │   service.go
│       │ 
│       └───implementation2
│           │   service.go
│   
└───cmd
    ...
```

To use a package, import the interface.

```go
package foobar

import "pkg/foo"

// Props are passed to the New function
type Props struct {
    FooService foo.Interface
}

// Service implements the package interface
type Service struct {
    props Props
}

// New returns a new service
func New(props Props) *Service {
    return &Service{
        props: props,
    }
}

// Props returns the service's props
function (s Service) Props() Props {
    return s.props
}
...
```

## Testing
Tests should be categorized into one of three types:
1. Unit
2. Integration
3. End-to-end (e2e)

Tests should be denoted in two ways. First, the test file name should end in the test type. e.g. `foo_unit_test.go`. Secondly, use a build tag inside the test file.

```go
// +build unit

func TestFooBar(t *testing.T) {
    ...
}
```

Each category of test can then be run as such: `$ go test -tags=unit`
