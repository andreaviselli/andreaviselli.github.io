---
title: "Robust forecast evaluation under extreme shocks"
date: 2026-11-05
draft: false
author: Andrea Viselli
description: "We address forecast evaluation in the presence of extreme, one-off shocks, such as the impact of Covid-19 on GDP."
summary: "Winsorizing the loss differential over a pre-specified instability window provides a simple correction to the Diebold–Mariano statistic that restores power without altering the size properties of the original test."
toc: false
math:
  enable: true
library:
  css:
    robust: css/pub-robust.css
spf_results:
  - sample: Whole sample
    spf: {afe: "0.0654", mse: "4.5118"}
    naive: {afe: "2.2313", mse: "31.1714"}
    dm: "1.458"
    dm_star: "6.147"
  - sample: Excluding pandemic
    spf: {afe: "−0.0034", mse: "2.2010"}
    naive: {afe: "2.3477", mse: "9.4551"}
---

Forecast evaluation has become standard practice at economic institutions such as central banks. An established approach introduced by Diebold and Mariano (1995; hereafter the DM test), is to test whether one forecast is statistically more accurate than another by considering the null hypothesis that the difference between the losses associated with the two forecasts is zero.

In our paper, published in the [International Journal of Forecasting](https://doi.org/10.1016/j.ijforecast.2026.10.005), [Fabrizio Iacone](https://www.unimi.it/it/ugov/person/fabrizio-iacone) and I study the issues with the DM test in the presence of extremely large differences in forecast error losses, which can eventually drive the power of the test towards zero for a given theoretical size.

We propose a simple fix that applies **winsorization** to the loss differentials to restore the power of the test and illustrate how to use it to evaluate nowcasts of US real GDP growth.

I briefly illustrate our proposed test in the remainder of this post. (See also the interactive [dashboard](/dm-dashboard/#simulation), where you can perform Monte Carlo simulations to study the power and size of the test and apply the test to your data.) The code is available [here](https://github.com/andreaviselli/robust-fcast-eval-extreme-shocks).



## Winsorized loss differential

For a loss function $L(\cdot)$ and forecast errors $\hat e_t$ and $\tilde e_t$, denote the loss differential as $d_t=L(\hat e_t)-L(\tilde e_t)$. Our interest lies in testing the null hypothesis $H_0: \text{E}(d_t) = 0$ for $t=1,\ldots,T$, where $T$ is the length of the evaluation sample.

We assume that

$$d_t = \delta_1 T^{-1/2} + \delta_2 T^\alpha I_t(\tau) + u_t,$$

where the indicator $I_t(\tau)$ takes the value 1 if $t=⌊\tau T⌋$ and 0 otherwise, $\delta_1 T^{-1/2}$ is a Pitman drift, $\delta_2 T^\alpha$ is the scale of the instability relative to the sample size, and $u_t$ is a zero-mean process. Extreme shocks occur when $I_t(\tau)=1$ and are represented by $\alpha\ge 1/2$ and $\delta_2\ne 0$ (see [Iacone et al., 2025](https://doi.org/10.1093/ectj/utaf018), or my previous [post](/posts/pub_comparing/)). Importantly, we assume that $\tau$ is known in advance.

To prevent an undesirable loss in power, we propose to winsorize the effect of the shock. Denoting

$$d_{\inf}=\inf_{t\ne⌊\tau T⌋}\\{d_t\\},\quad d_{\sup}=\sup_{t\ne⌊\tau T⌋}\\{d_t\\},$$

we set

$$
d^\ast_{⌊\tau T⌋}=\begin{cases}
d_{\inf}, &\text{if } d_{⌊\tau T⌋}<d_{\inf},\\\\
d_{\sup}, &\text{if } d_{⌊\tau T⌋}>d_{\sup},\\\\
d_{⌊\tau T⌋}, &\text{if } d_{\inf}\le d_{⌊\tau T⌋}\le d_{\sup},
\end{cases}
$$

and compute the usual DM test statistic using $\\{d_1,\ldots,d^\ast_{⌊\tau T⌋},\ldots,d_T\\}$.

In our Monte Carlo simulations, we show that winsorization restores power without altering the size properties of the test.

## Empirical application to US real GDP growth

We compare nowcasts of quarterly real GDP growth from the Survey of Professional Forecasters (SPF) against a benchmark of zero quarterly GDP growth.

{{< image src="/images/2026-SPF-errors.png" alt="SPF and benchmark errors, 2000–2024" caption="**Fig. 1.** Errors associated with the quarterly SPF nowcasts (solid line) and the naive benchmark model (dotted line) over the period 2000:Q1 to 2024:Q4." >}}

The mean squared errors (MSE) in Table 3 clearly favor the SPF forecasts during the ordinary period, and this advantage becomes even more pronounced when the Covid-19 observations are included.

{{< spf-results caption="**Table 3.** Forecast error summary and Diebold–Mariano test." >}}
*Notes.* AFE denotes the average forecast error. The pandemic period refers to 2020:Q1–2020:Q3. DM\* denotes the winsorized Diebold–Mariano statistic. The 5% critical value is 2.261.
{{< /spf-results >}}

Even using a weak benchmark, the standard DM test fails to reject the null hypothesis of equal predictive ability (DM = 1.458). After winsorizing the three pandemic observations, we find that the SPF forecasts outperform the naïve benchmark (DM\* = 6.147).
