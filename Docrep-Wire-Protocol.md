The docrep wire protocol uses [[MessagePack|http://msgpack.org]] as its serialisation protocol. Data types and specific values mentioned in this protocol are defined in the MessagePack specification.

This is the description for wire protocol version 2.

## Notation

* `{ key : val }` means a map, where each key is of type `key` and each value is of type `val`
* `[ val ]` means a variable length array, where each value is of type `val`
* `( val_0, val_1, ..., val_n )` means a fixed-length array, where each values type is explicitly defined
* `x*` means the type `x` is repeated zero to many times

## Definition

```
<wire> ::= <doc>*
<doc>  ::= <wire_version> <klasses> <stores> <doc_instance> <instances_groups>

<wire_version> ::= unsigned_int  # version number of the wire protocol

<klasses>     ::= [ <klass> ]
<klass>       ::= ( <klass_name>, <fields> )
<klass_name>  ::= utf8_string  # the name of the annotation type. the name of the Document type is "__meta__"

<fields>      ::= [ <field> ]
<field>       ::= { <field_type> : <field_val> }
<field_type>  ::= 0  # NAME => the name of the field
<field_type>  ::= 1  # POINTER_TO => the <store_id> that this field points into
<field_type>  ::= 2  # IS_SLICE => whether or not this field is a "Slice" field
<field_type>  ::= 3  # IS_SELF_POINTER => whether or not this field is a self-pointer. IS_SELF_POINTER and POINTER_TO are mutually exclusive.
<field_type>  ::= 4  # IS_COLLECTION => whether or not this field is a collection. IS_COLLECTION and IS_SLICE are mutually exclusive.
<field_val>   ::= utf8_string   # if <field_type> == NAME
<field_val>   ::= unsigned_int  # if <field_type> == POINTER_TO; a <store_id>
<field_val>   ::= nil           # if <field_type> ∈ {IS_SLICE, IS_SELF_POINTER, IS_COLLECTION}

<stores>      ::= [ <store> ]
<store>       ::= ( <store_name>, <klass_id>, <store_nelem> )
<store_name>  ::= utf8_string   # the serialised name for this store
<store_nelem> ::= unsigned_int  # the number of objects in this store

<doc_instance> ::= <instances_nbytes> <instance>

<instances_groups> ::= <instances_group>*  # there will be one for each store. the i'th instances_group belongs to the i'th store
<instances_group>  ::= <instances_nbytes> <instances>
<instances_nbytes> ::= unsigned_int    # number of bytes on the stream to store <instances>
<instances>        ::= <instance>      # if this is a singleton instance of the current type
<instances>        ::= [ <instance> ]  # otherwise
<instance>         ::= { <field_id> : <obj_val> }
<obj_val>          ::= msgpack object, dependant on the type of the field
```

Here, `klass_id` and `field_id` are unsigned integers, and represent the index into the `klasses` and `fields` arrays respectively.

Semantically, slices are always `(inclusive, exclusive)`, and are stored on the wire as `(start point, length)` rather than `(start point, end point)`.


## Versions

### Changes in this version

* Added `<wire_version>`
* Added `IS_SELF_POINTER`
* Added `IS_COLLECTION`
* Updated value for `IS_SLICE` key to be `nil` instead of `true`

### Previous versions

* [[Docrep Wire Protocol v1]]