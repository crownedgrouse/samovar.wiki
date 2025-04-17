# NPM/Elixir syntax equivalences

|     NPM       |    Elixir     |   Comment                        |   
| ------------- | ------------- | -------------------------------- | 
| '='           | `==`          | Only version                     |
| `>`           | `>`           | Anything later than              |
| `<`           | `<`           | Anything older than              |
| `>=`          | `>=`          | Anything later or equal than     |
| `<=`          | `<=`          | Anything older or equal than     |
| ` `           | `and`         | Condition `and` between versions |
| `\|\|`        | `or`          | Condition `or` between versions  |
| `~x.y.z`      | `~> x.y.0`    | Allows patch-level changes if a 
                                  minor version is specified on the 
                                  comparator. Allows minor-level 
                                                 changes if not.   |
| `^x.y.z`       | `~> x.y`     | Allows changes that do not modify 
                                  the left-most non-zero element in 
                                  the [major, minor, patch] tuple  |
