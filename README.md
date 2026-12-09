# MixCompare
Sanity-check and compare mixes and mastering. Pure DSP analysis (not AI). 

Try it live on my site here: https://www.pftq.com/mixcompare/

Demo from Waterflame here: https://youtu.be/G88OdVTVtZ8

This is a simple tool I've been developing recently, mainly so Waterflame and I can objectively prove we're not hearing things in our head when we can hear things other people can't.  It detects when vocals are too forward or behind, high-end is too harsh, sibilance, crackling/pops, stereo too wide, etc.  It turns out a lot of things we check for in mastering and mixing can actually be calculated to specific rules/formulas (see credits, many are industry standard), but obviously there always are exceptions. It's particularly useful for relative comparison between mixes of the same song to be sure you actually heard the difference you think there is and for convincing others who don't believe you.

What's been most interesting developing this script is seeing just how many commercial mixes pass with flying colors on this even though it's purely rule-based (didn't require AI or machine learning algos!).  It's pretty much confirmed for me there really is a fixed mathematical formula to good mixing/mastering, and it really is not subjective or based on taste since it's so consistent across all major label songs and genres (despite so many people keep telling me otherwise).  The other thing I learned is there's no distinction between a well-mastered vocal song and well-mastered instrumental; the good instrumentals pass the same mastering checks as good songs, and the toggle on this tool is just placebo. Lastly just to make sure people use this the right way, it errs on passing unless it can confidently identify issues, so this should be treated as a safety check for things you might have missed, rather than the other way around.

Everything runs locally on your computer only.  Nothing is uploaded or sent online. You can disconnect the internet after loading the page, and it'll still analyze your music just fine.

<hr />

<img width="1173" height="367" alt="image" src="https://github.com/user-attachments/assets/154f7f8c-b6bc-4b37-8e13-50c7a8459c9d" />

<img width="1162" height="643" alt="image" src="https://github.com/user-attachments/assets/56a92810-7530-4bdd-be3f-68c5dd2b77ad" />


<img width="1096" height="869" alt="image" src="https://github.com/user-attachments/assets/9d2ccef6-0775-4e38-8c28-772d735e9342" />

# Indie Pop and J-Pop examples... 
<img width="1434" height="656" alt="image" src="https://github.com/user-attachments/assets/d28c7fdc-5f63-46e4-918b-5cf5c09b8a4b" />


# Commercial release examples...
<img width="1426" height="682" alt="image" src="https://github.com/user-attachments/assets/f00bbf16-a5b8-434d-9c94-1fe803fe99fd" />
<img width="1133" height="615" alt="image" src="https://github.com/user-attachments/assets/b76f0de6-be10-4831-a5f6-12fce8e355cf" />
<img width="1150" height="628" alt="image" src="https://github.com/user-attachments/assets/93487f4b-8b5c-43e2-8cfe-5d13271abcc5" />
<img width="1418" height="874" alt="image" src="https://github.com/user-attachments/assets/7f976325-2878-4960-a6f2-c50fdc662804" />

# It detects crackle and pops too...
<img width="1468" height="395" alt="image" src="https://github.com/user-attachments/assets/cdc22768-15b1-4b23-89d3-0a3fe51a5f2b" />

# and 10khz sibilance for people who can't hear it
<img width="1133" height="551" alt="image" src="https://github.com/user-attachments/assets/8281f788-74c6-4b88-b4e3-0d6459ca8cb7" />
<img width="969" height="572" alt="image" src="https://github.com/user-attachments/assets/107c0440-6c7c-40f4-89d8-583fd22efaa9" />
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
