## Agruments

- `--length` length of the password (default is 16)
- `--lowercase` include lowercase letters
- `--uppercase` include uppercase letters
- `--numbers` include numbers
- `--symbols` include symbols

## Examples

Generate a 16-length password from lowercase/uppercase letters, numbers and symbols
```bash
python pwd_generator.py
```

Generate a 12-length password from lowercase/uppercase letters, numbers and symbols
```bash
python pwd_generator.py --length 12
```

Generate a 18-length password from lowercaseletters and symbols
```bash
python pwd_generator.py --length 18 --symbols --lowercase
```