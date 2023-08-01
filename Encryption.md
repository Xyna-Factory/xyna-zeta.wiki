Xyna provides encryption endpoints to en- and decrypt a list of strings. To decrypt a string you must have the same session that has been used to encrypt it.

# Usage
Use the encryption endpoints `encode` and `decode` of the [ApiService](https://github.com/Xyna-Factory/xyna-zeta/blob/a2c796ccc83af3442263c2afcc35a7ea442b5223/api/api.service.ts#L769).

## Example
```
api.encode([key]).subscribe(encodedKeys => {
  ... = encodedKeys[0] ?? '';
});
```