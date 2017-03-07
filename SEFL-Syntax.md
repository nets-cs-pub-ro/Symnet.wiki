SEFL Syntax
===========

### Base language structures

- `tag`: `'tag_id'`; `'L3'`, `'L2'`
- `tag_expression`: an arithmetic expression encolsed in square brackets using + or - and numbers or tags, parenthesis are not allowed; `['L2' + 100]`, `['L2' + 'L3' - 15 + 100]`
- `lvalue`
    - Metadata field: `"id"`; `"flag"`
    - Tag expression: `tag_expression`; `['L2']`, `['L2' + 15]`
- `rvalue`:
    - Tag expression
    - Metadata field
    - + or - and the above ones, no paranthesis; `[`L2` + 100] + "sum" - 10 + ['L3']`

### Instructions

One instruction per line, empty lines are allowed.
<!-- **MP:**De ce? pare restrictiv. R: Altfel trebuie cu ; -->

Only single line comments are allowed currently, a comment line starts with a `#`.

- Allocate `lvalue[, size]`, for example: `"IPSrc"`, "`L2` + 15, 100" _if a tag expression is used, the size is mandatory._
- Assign: `lvalue = rvalue`
- Constrain:
    - `lvalue <- arithmetic_constraint`
    - `lvalue <- ! arithmetic_constraint`
    - `lvalue <- arithmetic_constraint | arithmetic_constraint`
    - `lvalue <- arithmetic_constraint & arithmetic_constraint`
    - any permutation of these using proper placing of the parenthesis
<!-- **MP:** Este necesar simbolul <- ? R: Este, altfel whitespace nu ar mai fi nesemnificativ și nu știu dacă e asta o soluție -->

- Exists: `? lvalue`
<!-- **MP:** Nu-mi amintesc de instructiunea asta. R: E nouă, e ceva care verifică alocarea. -->

- If: `if (constrain_instruction) instruction_block else instruction_block`
- Create tag: `tag(id, tag_expression)`; `tag(L2, 0)`, `tag(Encap, `L2` - 200)`
- Instruction blocks:
    - sequential instruction block(basic): `{instructions}`
<!-- **MP:** Eu as propune `{i1; i2; ... ; in}`. Nu sunt sigur ca am inteles ce propui tu R: Asta, da -->
    - fork: `f{instructions}`
<!-- **MP:** Eu as propune `{i1 || i2  ... || in}` R: Mi se pare dubios de făcut tracking într-un bloc separatorilor - vor apărea și ; și || pentru ca nu toate instrucțiunile vor fi fork-uite -->
    - parallel: `p{instructions}`
<!-- Ce face instructiunea parallel? R: De la P4, încă nu e implementată -->
- Destroy tag: `untag(id)`
- Deallocate: `! lvalue`
<!-- **MP:** Pentru `Allocate` si `Deallocate`, eu am lasat varianta veche, pt ca nu sunt instructiuni 'standard'. Discutabil dc e bine sau nu -->
- Fail: `!`
- Forward: `-> port_id`
- Noop: `-`
<!-- **MP:** la amandoua ca si mai sus R: eu le-am prescurtat pentru concizie si pentru a nu crea impresia unui apel de funcție etc, ca nu sunt in sefl din astea -->
