# UPF Foundations
## 1. Power Domain
Power domain is group of the elements (modules, instances) which has common power charactersitics

All elements within a power domain
- Common supply nets
-  Operates same supply voltage
-  Can be controllered together
### Syntax
```tcl
create_power_domain domain_name [options]
```
- **domain_name** - unique identifier for the power domain
- **-include_scope** - included all the hierachical elements in the scope
- **-elements list** - includes the seleceted instances

### Examples

  #### Ex1. Top level (Primary Power Domain)
  ```tcl
  create_power_domain PD_TOP -include_scope
  ```

  #### Ex2. Including particular instances
  ```tcl
  create_power_domain PD_CPU -elements {u_inst_cpu}
  ```
