# Snippet from Verification.md



```python
# From tests/invariants/test_energy.py (Example)
import pytest
import numpy as np
from compitum.energy import free_energy
from hypothesis import given, strategies as st

@pytest.mark.invariants
def test_descent_lyapunov():
    components_t = {'quality': 0.8, 'latency': 0.2}  # Mock
    E_t = free_energy(components_t)
    components_tp1 = {'quality': 0.85, 'latency': 0.15}  # Improved
    E_tp1 = free_energy(components_tp1)
    assert E_tp1 <= E_t, "ΔE >0 violation—Lyapunov fail"

@given(st.lists(st.floats(min_value=0, max_value=1), min_size=2))
def test_feas_slack_nonneg(utilities):
    # Prop: Sorted utils → gap ≥0
    sorted_u = np.sort(utilities)[::-1]
    assert sorted_u[0] >= sorted_u[1], "Gap negative—infeas order"

```
