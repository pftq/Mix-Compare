# Mix-Compare
Sanity-check and compare mixes and mastering. Pure DSP analysis, no AI.

Simple tool that Waterflame and I use to objectively prove we're not hearing things in our head (usually because we can hear things other people can't).  Basic DSP analysis to gauge when vocals are too forward or behind, high-end is too harsh, etc.  The actual analysis is sometimes good, sometimes bad; it's more for relative comparison between mixes of the same song to be sure you actually heard the difference you think there is.

Try it live on my site here: https://www.pftq.com/mixcompare/



<img width="1203" height="402" alt="image" src="https://github.com/user-attachments/assets/092264ab-d1df-4f33-9b61-f054944ceefb" />

<img width="1151" height="603" alt="image" src="https://github.com/user-attachments/assets/b51ab1f0-fa59-4934-9457-ae7591aed18b" />

<img width="1123" height="735" alt="image" src="https://github.com/user-attachments/assets/1c103985-7e8b-4839-a173-81d7affa89ee" />

<img width="1180" height="515" alt="image" src="https://github.com/user-attachments/assets/9b8e8aac-9195-449d-9183-e334ca42c38f" />

<img width="1612" height="975" alt="image" src="https://github.com/user-attachments/assets/f701f456-d452-473d-90df-327bcb60e333" />

<img width="1168" height="531" alt="image" src="https://github.com/user-attachments/assets/ca51f961-8ae5-4fe6-b307-0d461edc5a1b" />

And finally objective proof that OG Waterflame had better sound.
<img width="1488" height="1057" alt="image" src="https://github.com/user-attachments/assets/716ab756-2727-4258-ade7-397722d254df" />
<img width="1408" height="1117" alt="image" src="https://github.com/user-attachments/assets/0bc1c0b1-da36-421a-b5a6-f2906e0c69e2" />

Credits (where many of the formulas/thresholds/standards come from):
-  Loudness & LRA: ITU-R BS.1770-4 / EBU R128 (K-weighting filter coefficients, 400 ms gating blocks, and 10th–95th percentile Loudness Range).
-  Biquad Filters (Sibilance / High-Pass): Robert Bristow-Johnson's Audio EQ Cookbook (standard 2nd-order digital biquad formulas)
-  Spectrum Analysis: Standard Cooley-Tukey Radix-2 FFT with a Hann window.
-  True Peak Estimation: 4x Catmull-Rom cubic interpolation (approximation of oversampled inter-sample peaks).
-  Audio Engine: Native browser Web Audio API (AudioContext & OfflineAudioContext).

License: © 2026 pftq · Licensed under GNU AGPL-3.0 (free to use; derivatives or hosted versions must keep credit and stay open-source).
