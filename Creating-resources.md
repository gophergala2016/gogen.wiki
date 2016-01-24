## Creating resources

Resources are base components that are used in Gogen generators as input. Generators can also create resources that can be usen in pipes by other generators.

Gogen package provides base set of **Resources**:
- Model
- APISchema

### Model Resource
Models are base resource needed for data manipulation. There are number of generators that are using *Models*. Base generator is ModelGenerator, generating definitions of provided models.

Let's create a basic **User** Model Resource.
```go
package model

import "github.com/gophergala2016/gogen"

// Create model User (represented by exported variable)
var User = &gogen.Model{
	// Every model must have it's name
	Name: "User",
	// Define model fields
	Fields: []gogen.Field{
		{
			Name: "Username",
			Type: gogen.String,
		},
		{
			Name: "Password",
			Type: gogen.String,
		},
		{
			Name: "Email",
			Type: gogen.String,
		},
	},
}
```

### APISchema Resource