A Rule is a way of restricting or placing boundaries on CALDERA

'''
rules:
  - action: DENY
    fact: file.sensitive.extension
    match: .*
  - action: ALLOW
    fact: file.sensitive.extension
    match: txt
'''