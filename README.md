import numpy as np
import matplotlib.pyplot as plt

t = np.linspace(0, 1, 100)
signal = np.sin(2*np.pi*5*t)
noisy = signal + np.random.normal(0, 0.5, len(t))
filtered = np.convolve(noisy, np.ones(5)/5, mode='same')

plt.plot(t, signal, label="Signal")
plt.plot(t, noisy, label="Noisy")
plt.plot(t, filtered, label="Filtered")
plt.legend()
plt.show()
