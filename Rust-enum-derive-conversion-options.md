| crate                 | req disc | req repr | catch all | alt val | core::Into | core::From | core::TryFrom | custom TryFrom | fn from | fn from unsafe | fn to |
| ----------------------|------------|-----------|-----------|---------|------------|------------|---------------|----------------|----------------|--------------------------|--------------|
| num_enum              | N          | Y         | Y         | Y       | Y          | Y          | N             | Y              | N | Y | N 
| enum-primitive-derive | Y          | N         | N         | N       | N          | N          | N             | Y              | N | N | N             |
| enumn                 | N          | N         | N         | N       | N          | N          | N             | N              | Y | N | N             |
  

 - [num_enum](https://docs.rs/num_enum/0.5.7/num_enum/)
   - traits: `num_enum::TryFromPrimitive`, `num_enum::FromPrimitive`, `core::Into`, `core::From` (all optional dependent on derive used)
   - defines optionally associated fn `from_unchecked()`.
   - no discriminants required
   - repr required (traits accept values equal to the repr type)
   - provides alternative value mapping support
   - catch all supported
 - [enum-primitive-derive](https://docs.rs/enum-primitive-derive/0.2.2/enum_primitive_derive/)
   - traits: `num_traits::ToPrimitive`, `num_traits::FromPrimitive`
   - discriminants required
   - no repr required (or used, traits accept values of multiple types, with suffixed fn's for each integer type)
   - no catch all or alternate value mappinging
 - [enumn](https://docs.rs/enumn/0.1.4/enumn/)
   - no traits
   - one assoc fn: `pub fn n(value: Repr) -> Option<Self>`
   - no discriminants required, but allowed/respected
   - no catch all
   - repr not required, will use generic Into<i64> if absent
 - enum-tryfrom
 - plain_enum
 - enum-repr
 - derive-try-from-primitive
 - cenum
 - boolenum
 - numeric-enum-macro
 - num-derive
 - [enumscribe_derive](https://docs.rs/enumscribe_derive/latest/enumscribe_derive/)
   - string to enum, enum to string derive
 - enum_primitive (old)
 - strum_macros (FromRepr)
 

Other lists:

 - https://internals.rust-lang.org/t/derive-tryfrom-for-c-like-enums/12940/5
