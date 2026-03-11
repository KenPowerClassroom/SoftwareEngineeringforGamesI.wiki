# All Rule Violations in Class G

## Rule 1: Passes the Tests (It Works)
- **`attack()` calculates `remaining = b - 5` but never assigns it back to `b`** — incomplete logic, mana not actually consumed
- **Can't verify if anything works** — no clear game logic flow, hard to reason about correctness

## Rule 2: Reveals Intention (Code is Clear)
- **Class name `G`** — meaningless, should be `Game` or `Combat`
- **Variable `a`** — should be `playerHealth`
- **Variable `b`** — should be `playerMana`
- **Variable `xx`** — should be `enemyHealth`
- **Variable `yy`** — should be `enemyMana`
- **Variable `d`** — should be `isGameOver`
- **Variable `t`** — should be `turnCount` (if it were actually used)
- **Function `f()`** — should be `damagePlayer()` or `playerTakeDamage()`
- **Function `g()`** — should be `damageEnemy()` or `enemyTakeDamage()`
- **Parameter `dmg`** — abbreviation, should be `damage`
- **`potentialDamage` is calculated but purpose unclear** — what was this for?

## Rule 3: No Duplication (DRY)
- **`f()` and `g()` contain identical damage logic** — both do: subtract damage, clamp to 0, check death
- **`heal()` and `enemyHeal()` contain identical healing logic** — both do: check mana, add health, clamp to max, subtract mana cost, increment turn
- **Magic numbers duplicated:** `10` (heal cost), `20` (heal amount), `100` (max health) appear multiple times without named constants

## Rule 4: Fewest Elements (Remove Unnecessary)
- **Private variable `t`** — incremented but never read or used anywhere in the class
- **`f()` returns `int`** — return value ignored in `enemyAttack()`, could be `void`
- **`g()` returns `int`** — return value ignored in `attack()`, could be `void`
- **`potentialDamage` in `attack()`** — calculated (`dmg * 2`) but never used
- **`remaining` in `attack()`** — calculated (`b - 5`) but never used or assigned back

---

**Total: ~23 distinct violations** across the 4 rules. The interplay is important — poor naming (Rule 2) makes it harder to spot duplication (Rule 3) and harder to verify correctness (Rule 1).