# MixCompare
Sanity-check and compare mixes and mastering. Pure DSP analysis, no AI. 

This is a simple tool that Waterflame and I are starting to use lately to objectively prove we're not hearing things in our head (usually because we can hear things other people can't).  Detects when vocals are too forward or behind, high-end is too harsh, sibilance, crackling/pops, stereo too wide, etc.  It turns out a lot of things we check for in mastering and mixing can actually be calculated to specific rules/formulas (see credits, many are industry standard), but obviously there always are exceptions or if you're trying to do something deliberate. It's more useful for relative comparison between mixes of the same song to be sure you actually heard the difference you think there is and for convincing others who don't believe you.

Try it live on my site here: https://www.pftq.com/mixcompare/

I think what's been most interesting developing this script is seeing just how many commercial mixes pass on this even though it's purely rule-based.  It's pretty much confirmed for me there really is a fixed mathematical formula to good mixing/mastering, and it really is not subjective or based on taste since it's so consistent across all major label songs and genres (despite what so many people keep telling me otherwise).  The other thing I learned is there's no distinction between a well-mastered vocal song and well-mastered instrumental; the good instrumentals pass the same mastering checks as good songs, and the toggle on this tool is just cosmetic / placebo. 

Everything runs locally on your computer only.  Nothing is uploaded or sent online. You can disconnect the internet after loading the page, and it'll still analyze your music just fine.

<hr />

<img width="1203" height="402" alt="image" src="https://github.com/user-attachments/assets/092264ab-d1df-4f33-9b61-f054944ceefb" />

<img width="1162" height="643" alt="image" src="https://github.com/user-attachments/assets/56a92810-7530-4bdd-be3f-68c5dd2b77ad" />


<img width="1096" height="869" alt="image" src="https://github.com/user-attachments/assets/9d2ccef6-0775-4e38-8c28-772d735e9342" />

# Indie and J-Pop examples... 
<img width="1434" height="656" alt="image" src="https://github.com/user-attachments/assets/d28c7fdc-5f63-46e4-918b-5cf5c09b8a4b" />


# Commercial release examples...
<img width="1426" height="682" alt="image" src="https://github.com/user-attachments/assets/f00bbf16-a5b8-434d-9c94-1fe803fe99fd" />
<img width="1133" height="615" alt="image" src="https://github.com/user-attachments/assets/b76f0de6-be10-4831-a5f6-12fce8e355cf" />
<img width="1150" height="628" alt="image" src="https://github.com/user-attachments/assets/93487f4b-8b5c-43e2-8cfe-5d13271abcc5" />

# It detects crackle and pops too...
<img width="1468" height="395" alt="image" src="https://github.com/user-attachments/assets/cdc22768-15b1-4b23-89d3-0a3fe51a5f2b" />

# and 10khz sibilance for people who can't hear it
<img width="1039" height="90" alt="image" src="https://github.com/user-attachments/assets/b6803f6a-5491-4103-8649-3c41474d5abf" />
<img width="921" height="532" alt="image" src="https://github.com/user-attachments/assets/61a8c6ec-e498-4c92-8341-43b0b4893075" />
<img width="1488" height="702" alt="image" src="https://github.com/user-attachments/assets/dc40d75e-ef15-46bb-ae2d-de3cb63c6b87" />
<img width="1236" height="733" alt="image" src="https://github.com/user-attachments/assets/134f6090-2c02-4c8f-96fa-fe0072ac2f61" />

# And finally objective proof that OG Waterflame mixed better. [Waterflame's reaction](https://youtu.be/G88OdVTVtZ8)
<img width="1488" height="1057" alt="image" src="https://github.com/user-attachments/assets/716ab756-2727-4258-ade7-397722d254df" />
<img width="1250" height="560" alt="image" src="https://github.com/user-attachments/assets/0a827c01-fd95-470a-85ff-6c766cffe96c" />

# And of course, ParagonX9 passes with flying colors.
<img width="1484" height="741" alt="image" src="https://github.com/user-attachments/assets/7d82f8dc-aeec-450d-a2e7-c91dc4a3b47b" />

# As does Lappy who produces amazing vocal songs.
<img width="1393" height="732" alt="image" src="https://github.com/user-attachments/assets/930d01d0-ef74-40bf-8942-119ee7bc95cf" />

# And my own personal track record I have to tout after being told for so many years I didn't know what I was doing. :(
<img width="1120" height="585" alt="image" src="https://github.com/user-attachments/assets/190e7b52-62d1-4ce9-ae95-4bdb0aac058b" />


<hr />

Credits (where many of the formulas/thresholds/standards come from):

-  Loudness & LRA: ITU-R BS.1770-4 / EBU R128 (K-weighting filter coefficients, 400 ms gating blocks, and 10th–95th percentile Loudness Range).
-  Biquad Filters (Sibilance / High-Pass): Robert Bristow-Johnson's Audio EQ Cookbook (standard 2nd-order digital biquad formulas)
-  Spectrum Analysis: Standard Cooley-Tukey Radix-2 FFT with a Hann window.
-  True Peak Estimation: 4x Catmull-Rom cubic interpolation (approximation of oversampled inter-sample peaks).
-  Audio Engine: Native browser Web Audio API (AudioContext & OfflineAudioContext).

License: © 2026 pftq. All rights reserved. Free for personal/commercial use; no hosting, redistribution, or derivative works.
