# Examples Tour (lightweight)

This notebook accompanies the wiki Examples page with a safe, CI-friendly tour.
It verifies imports and points to runnable scripts under `examples/`.


```python
import compitum
print('Compitum version:', getattr(compitum, '__version__', 'unknown'))
print('Modules:', sorted(compitum.__all__))

```

    Compitum version: 0.1.1
    Modules: ['boundary', 'coherence', 'constraints', 'control', 'energy', 'metric', 'router']


## Scripts you can run locally

- examples/: curated examples that exercise router components.
- Use `pip install -e .` in your venv before running.
