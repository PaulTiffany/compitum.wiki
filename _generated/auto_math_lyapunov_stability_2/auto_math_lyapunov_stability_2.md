# Snippet from Math-Lyapunov-Stability.md



```python
def auto_tune_factors(trajectory_data):
    """
    Find optimal beta and alpha from historical data.
    
    Args:
        trajectory_data: List of (E_t, E_tp1) tuples.
    
    Returns:
        Tuple of (best_beta, best_alpha, acceptance_rate).
    """
    best_acceptance = 0
    best_params = None
    
    for beta in [0.3, 0.5, 0.7, 0.9]:
        for alpha in [1.01, 1.05, 1.1, 1.2]:
            controller = LyapunovController(
                shrink_factor=beta,
                expand_factor=alpha
            )
            
            accepts = 0
            for E_t, E_tp1 in trajectory_data:
                _, accept, _ = controller.lyapunov_gate(E_t, E_tp1)
                if accept:
                    accepts += 1
            
            acceptance_rate = accepts / len(trajectory_data)
            
            # Target acceptance rate: 70-90%
            if 0.7 <= acceptance_rate <= 0.9:
                if acceptance_rate > best_acceptance:
                    best_acceptance = acceptance_rate
                    best_params = (beta, alpha)
    
    return best_params if best_params else (0.5, 1.05), best_acceptance

# Example usage
trajectory = [(1.0, 0.8), (0.8, 0.6), (0.6, 0.7), (0.7, 0.5), (0.5, 0.4)]
beta, alpha, rate = auto_tune_factors(trajectory)
print(f"Optimal: beta={beta}, alpha={alpha}, rate={rate:.1%}")

```
