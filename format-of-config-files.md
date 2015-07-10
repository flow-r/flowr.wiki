## f l o w r     config
 Example:
```
name	value
flow_parse_torque	"(.?)\\..*"
flow_parse_moab	(.*)
```

- Tab delimited
- The files needs a header of: `name<TAB>value`
- lines with `##` are removed (comments)
- Quotes are removed when reading it
- `flow_parse_torque` gets a value: `(.?)\\..*`
- `flow_parse_moab` get a value: `(.*)`
- Each time you edit the file, its good to test it using:

```
x="~/flowr/conf/flowr.conf"
myopts = load_conf(x); myopts
```