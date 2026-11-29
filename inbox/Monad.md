
- subclass of:: [[Applicative Functor]]

## Functions

```haskell
class Monad m where
(>>=)  :: m a -> (  a -> m b) -> m b
(>>)   :: m a ->  m b         -> m b
return ::   a                 -> m a
```

### Operators

- `(>>=)` is infix form of `bind`

## Laws

```haskell
return a >>= k                  =  k a
m        >>= return             =  m
m        >>= (\x -> k x >>= h)  =  (m >>= k) >>= h
```

## Common monads

- Maybe 
- List

## References and further reading 

- [Monad](https://wiki.haskell.org/Monad) on the HaskellWiki.
- [A list is a monad (part 1) | Alex Yorke](https://alexyorke.github.io//2025/06/29/a-list-is-a-monad/)