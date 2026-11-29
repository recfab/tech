Generates prime numbers up to a given limit

```python
def sieve(n):
  not_prime = []
  for i in range(2, n + 1):
    if i not in not_prime:
      print(i)
      for j in range(i * i, n + 1, i):
        not_prime.append(j)
```

https://eli.thegreenplace.net/2023/my-favorite-prime-number-generator/

https://en.m.wikipedia.org/wiki/Sieve_of_Eratosthenes

