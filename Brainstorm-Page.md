How is data represented in hierarchical file formats?

| Format | Dimension | Example                      | Represented Data          |
|--------|-----------|------------------------------|---------------------------|
| txt    | 1         | element                      | (element) |
| csv    | 2         | row, col: element            | (row, col,       element) |
| xlsx    | 2         | row, col: element            | (row, col,       element) |
| xml    | n         | <tag attr=""> element </tag> | (tag, attribute, element) |
| json   | n         | tag: element                 | (tag, element) | 
| YAML   | n         | tag: element                 | (tag, element) |