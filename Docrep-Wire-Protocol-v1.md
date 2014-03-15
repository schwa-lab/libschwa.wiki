## Definition

```
<wire> ::= <doc>*
<doc>  ::= <klasses> <stores> <doc_instance> <instances_groups>

<klasses>     ::= [ <klass> ]
<klass>       ::= ( <klass_name>, <fields> )
<klass_name>  ::= STRING # the name of the annotation type. the name of the Document type is "__meta__" 

<fields>      ::= [ <field> ]
<field>       ::= { <field_type> : <field_val> }
<field_type>  ::= 0 # NAME => the name of the field
<field_type>  ::= 1 # POINTER_TO => the <store_id> that this field points into
<field_type>  ::= 2 # IS_SLICE => whether or not this field is a "Slice" field
<field_val>   ::= STRING # if <field_type> == NAME
<field_val>   ::= UINT   # if <field_type> == POINTER_TO; a <store_id>
<field_val>   ::= TRUE   # if <field_type> == IS_SLICE

<stores>      ::= [ <store> ]
<store>       ::= ( <store_name>, <klass_id>, <store_nelem> )
<store_name>  ::= STRING # the serialised name for this store
<store_nelem> ::= UINT   # the number of objects in this store

<doc_instance> ::= <instances_nbytes> <instance>

<instances_groups> ::= <instances_group>* # there will be one for each store. the i'th instances_group belongs to the i'th store
<instances_group>  ::= <instances_nbytes> <instances>
<instances_nbytes> ::= UINT # number of bytes on the stream to store <instances>
<instances>        ::= <instance>     # if this is a singleton instance of the current type
<instances>        ::= [ <instance> ] # otherwise
<instance>         ::= { <field_id> : <obj_val> }
<obj_val>          ::= msgpack object, dependant on the type of the field
```