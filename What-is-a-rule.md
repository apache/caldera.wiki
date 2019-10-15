A Rule is a way of restricting or placing boundaries on CALDERA. Rules are directly related to [facts](https://github.com/mitre/caldera/wiki/What-is-a-fact) and should be included in a fact sheet.

Rules act similar to firewall rules and have three key components: fact, action, and match
1. **Fact** specifies the name of the fact that the rule will apply to.
2. **Action** (ALLOW,DENY) will allow or deny the fact from use if it matches the rule.
3. **Match** regex rule on a fact's value to determine if the rule applies.

**Example**
```
rules:
  - action: DENY
    fact: file.sensitive.extension
    match: .*
  - action: ALLOW
    fact: file.sensitive.extension
    match: txt
```
In this example the outcome is that only the txt file extension will be used.