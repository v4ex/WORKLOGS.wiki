# More Info dir()
- https://stackoverflow.com/questions/26818007/python-dir-how-can-i-differentiate-between-functions-method-and-simple-att/26818223

```python
[(member, 'function' if callable(getattr(object, member)) else 'attribute') for member in dir(object)]
```
