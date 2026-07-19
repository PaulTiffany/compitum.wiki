# Snippet from Math-SPD-Metrics-and-Riemannian-Geometry.md



```python
import numpy as np

from compitum.metric import SymbolicManifoldMetric

# Example Usage: Embed and Measure
np.random.seed(42)

# Generate synthetic embeddings
D = 35     # Dimension
rank = 4   # Low-rank factor rank

# The real SymbolicManifoldMetric owns its low-rank factor L internally --
# it does NOT accept an L matrix as a constructor argument. The constructor
# signature is (D, rank, delta=1e-3); L is initialized as
# np.random.randn(D, rank) * 0.01 inside __init__.
metric = SymbolicManifoldMetric(D=D, rank=rank, delta=1e-3)

# Sample points
x = np.random.randn(D)
y = x + 0.1 * np.random.randn(D)  # Nearby point

# distance() returns a (d, sigma) tuple, not a bare float. `sigma` is an
# uncertainty estimate derived from a Ledoit-Wolf shrinkage covariance of
# past whitened residuals (0.1 as a default before enough history accrues).
d_M, sigma = metric.distance(x, y)
d_euclidean = np.linalg.norm(x - y)

print("SPD Metric Distance Computation")
print("=" * 50)
print(f"Dimension D: {D}")
print(f"Rank: {rank}")
print(f"Regularization delta: {metric.delta}")
print(f"Mahalanobis distance d_M: {d_M:.4f}")
print(f"Distance uncertainty sigma: {sigma:.4f}")
print(f"Euclidean distance: {d_euclidean:.4f}")
print(f"Ratio d_M / d_euclidean: {d_M / d_euclidean:.4f}")

# There is no condition_number() or low_rank_fit() method on this class.
# To inspect the SPD matrix directly, use the real metric_matrix() method:
M = metric.metric_matrix()
eigvals = np.linalg.eigvalsh(M)
print(f"Condition number of M (via metric_matrix()): {eigvals.max() / eigvals.min():.2e}")

```
