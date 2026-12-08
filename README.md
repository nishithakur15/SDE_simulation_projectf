This project shows parametric estimation of an exact-likelihood fit for an OU process. It also shows nonparametric estimators for drift and diffusion coefficient using kernel estimators. The Monte Carlo study shows that error for the estimators of diffusion term keeps decreasing as we sample more finely. The OU process leads to kernel estimators that track the true drift and diffusion without assuming linearity.

The code consists of Euler-Maruyama and exact Ornstein-Uhlenbeck samplers, and gives figures for OU fit, MC sampling, and a nonlinear case, where the linear model fails
