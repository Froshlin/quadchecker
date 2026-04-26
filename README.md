# QUADCHECKER

## Team Members
- Joshua Oni
- Olivia Akalazu
- Paul Adekomi

## Description
Quadchecker is a program that reads a shape from standard input and identifies which Quad function (QuadA, QuadB, QuadC, QuadD, or QuadE) generated it. It also returns the dimensions (width and height) of the shape.

If the input does not match any known quad pattern, the program outputs:

```text
NOT A FUNCTION
```

If multiple quads match the same shape, they are displayed in alphabetical order and separated by ` || `.

---

## Usage

Example:
```bash
./quadA 3 3 | go run .
```
Output:
```text
[quadA] [3] [3]
```
---

Multiple matches example:
```bash
./quadC 1 1 | go run .
```
Output:
```text
[quadC] [1] [1] || [quadD] [1] [1] || [quadE] [1] [1]
```

Invalid input:

## Usage:
```bash
echo "hello" | go run .
```

Output:
```text
Not a quad function
```