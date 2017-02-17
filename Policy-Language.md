# Verification algorithm

===== Verification algorithm =====

**check(`    f:Formula`    , `    p:Instruction`    , `    s:State`    ) : Formula**
  * case `    p`     = `    {q<sub>1</sub> **;** q<sub>2</sub> **;** ... **;** q<sub>m</sub>} **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>`    : 
    * `    check(f, q<sub>1</sub> **;** q<sub>2</sub> **;** ... **;** q<sub>m</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>, s)`     //flattening nested instruction blocks//
  * case `    p`     = `    {q<sub>1</sub> **||** q<sub>2</sub> **||** ... **||** q<sub>m</sub>} **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>`    : 
    * `    check(f, {q<sub>1</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>} **||** {q<sub>2</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>} **||** ... **||** {q<sub>m</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>}, s)`     //flattening nested instruction blocks//
  * case `    p`     = `    p<sub>1</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>`    : 
    * `    s`    ' = execute `    p<sub>1</sub>`     in state `    s`    
    * if `    s`    ' is a failing state, then return `    f`     which is true.
    * otherwise: 
      * if `    eval_seq(f,s')`     yields true or false, then return `    f`     with the corresponding value.
      * else `    check(f,p,s')`    , i.e. continue execution.
  * case

**eval_seq(`    f:Formula`    , `    s:State`    ):Formula**
  * case `    f`     = `    AG(f')`     or `    EG(f')`    
    * if `    eval_seq(f',s)`     is False, then return `    f`     which is false.
    * otherwise, if `    f`    ' is pending, then `    f`     would be true in this state if it is true in a next state. Also, if `    f`    ' is true, we still need to check it in the next state (due to the temporal operator `    G`    ), which amounts to checking `    f`     in the next state. Hence return `    f`     which is **pending**.
  * case `    f`     = `    AF(f')`     or `    EF(f')`    
    * if `    eval_seq(f',s)`     is True, then return `    f`     which is **true**.
    * otherwise, if `    f`    ' is pending, then `    f`     would be true in this state if it is true in a next state. Also, if `    f`    ' is **false**, we need to check it in the next state (due to the temporal operator `    F`    ), which amounts to checking `    f`     in the next state. Hence return `    f`     which is **pending**.
  * case `    f`     is `    f<sub>1</sub> AND f<sub>2</sub>`    
    * if eval_seq(f<sub>1</sub>,s) is true **and** eval_seq(f<sub>2</sub>,s) is true, return `    f`     which is true.
    * if eval_seq(f<sub>1</sub>,s) is false **or** eval_seq(f<sub>2</sub>,s) is false, return `    f`     which is false.
    * otherwise return `    f`     which is pending.
  * case `    f`     is `    f<sub>1</sub> OR f<sub>2</sub>`    
    * if eval_seq(f<sub>1</sub>,s) is true **or** eval_seq(f<sub>2</sub>,s) is true, return `    f`     which is true.
    * if eval_seq(f<sub>1</sub>,s) is false **and** eval_seq(f<sub>2</sub>,s) is false, return `    f`     which is false.
    * otherwise return `    f`     which is pending.
  * case `    f`     is `    NOT f`    '
    * if eval_seq(f') is true return `    f`     which is false.
    * if eval_seq(f') is false return `    f`     which is true.
    * otherwise return `    f`     which is pending.
  * case `    f`     which is //atomic// (a SEFL program `    p`    )
    * construct `    complement(p)`     and execute it in the current state. If there exist successful paths, `    f`     is false, otherwise it is true.

**complement(p:Program) : Program **
  * case `    p`     = `    {q<sub>1</sub> **;** q<sub>2</sub> **;** ... **;** q<sub>m</sub>}`    
    * return `    {complement(q<sub>1</sub>) **||** complement(q<sub>2</sub>) **||** ... **||** complement(q<sub>m</sub>)}`    
  * case `    p`     = `    Constrain(v,e)`     return `    Constrain(v,complement(e))`    


**check(`f:Formula`, p:Instruction, s:State) : Formula**
  * case p = {q<sub>1</sub> **;** q<sub>2</sub> **;** ... **;** q<sub>m</sub>} **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>: 
    * check(f, q<sub>1</sub> **;** q<sub>2</sub> **;** ... **;** q<sub>m</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>, s) //flattening nested instruction blocks//
  * case p = {q<sub>1</sub> **||** q<sub>2</sub> **||** ... **||** q<sub>m</sub>} **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>: 
    * check(f, {q<sub>1</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>} **||** {q<sub>2</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>} **||** ... **||** {q<sub>m</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>}, s) //flattening nested instruction blocks//
  * case p = p<sub>1</sub> **;** p<sub>2</sub> **;** ... **;** p<sub>n</sub>: 
    * s' = execute p<sub>1</sub> in state s
    * if s' is a failing state, then return f which is true.
    * otherwise: 
      * if eval_seq(f,s') yields true or false, then return f with the corresponding value.
      * else check(f,p,s'), i.e. continue execution.
  * case

**eval_seq( f : Formula, s : State) : Formula**
  * case f = AG(f') or EG(f')
    * if eval_seq(f',s) is False, then return f which is false.
    * otherwise, if f' is pending, then f would be true in this state if it is true in a next state. Also, if f' is true, we still need to check it in the next state (due to the temporal operator G), which amounts to checking f in the next state. Hence return f which is **pending**.
  * case f = AF(f') or EF(f')
    * if eval_seq(f',s) is True, then return f which is **true**.
    * otherwise, if f' is pending, then f would be true in this state if it is true in a next state. Also, if f' is **false**, we need to check it in the next state (due to the temporal operator F), which amounts to checking f in the next state. Hence return f which is **pending**.
  * case f is f<sub>1</sub> AND f<sub>2</sub>
    * if eval_seq(f<sub>1</sub>,s) is true **and** eval_seq(f<sub>2</sub>,s) is true, return f which is true.
    * if eval_seq(f<sub>1</sub>,s) is false **or** eval_seq(f<sub>2</sub>,s) is false, return f which is false.
    * otherwise return f which is pending.
  * case f is f<sub>1</sub> OR f<sub>2</sub>
    * if eval_seq(f<sub>1</sub>,s) is true **or** eval_seq(f<sub>2</sub>,s) is true, return f which is true.
    * if eval_seq(f<sub>1</sub>,s) is false **and** eval_seq(f<sub>2</sub>,s) is false, return f which is false.
    * otherwise return f which is pending.
  * case f is NOT f'
    * if eval_seq(f') is true return f which is false.
    * if eval_seq(f') is false return f which is true.
    * otherwise return f which is pending.
  * case f which is //atomic// (a SEFL program p)
    * construct complement(p) and execute it in the current state. If there exist successful paths, f is false, otherwise it is true.

**complement(p:Program) : Program**
  * case p = {q<sub>1</sub> **;** q<sub>2</sub> **;** ... **;** q<sub>m</sub>}
    * return {complement(q<sub>1</sub>) **||** complement(q<sub>2</sub>) **||** ... **||** complement(q<sub>m</sub>)}
  * case p = Constrain(v,e) return Constrain(v,complement(e))