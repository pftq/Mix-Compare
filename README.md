# MixCompare
Sanity-check and compare mixes and mastering. Pure DSP analysis (not AI). 

Try it live on my site here: https://www.pftq.com/mixcompare/

Demo from Waterflame here: https://youtu.be/G88OdVTVtZ8

This is a simple tool I've been developing recently, mainly so Waterflame and I can objectively prove we're not hearing things in our head when we can hear things other people can't.  It mainly checks for technical problems (see metrics further down) - when vocals are too forward or behind, high-end is too harsh, sibilance, crackling/pops, stereo too wide, etc.  It turns out a lot of things we check for can actually be calculated to specific rules/formulas, but obviously there always are exceptions or things done intentionally. It's particularly useful for relative comparison between versions of the same song to be sure you actually heard the difference you think there is.  

This might be more mastering than mixing depending on who you ask - the lines seem to blur a lot lately, but this should be used when the song is nearly done.  It is also meant for vocal songs or instrumentals with strong theme/melody focus (not background).  And lastly, it errs on the side of passing unless it can confidently identify the problems (so use as a safety check, not as a "done" check).  This was made specifically to identify "overcooking" a song, doing too much processing that it introduces artifacts or imbalance.

What's been most interesting developing this script is seeing just how many commercial songs pass with flying colors on this even though it's purely rule-based (didn't require AI or machine learning algos!).  It's pretty much confirmed for me there really is a fixed mathematical formula that a lot of the industry is adhering to, and it really is not subjective or based on taste since it's so consistent.

Everything runs locally on your computer only.  Nothing is uploaded or sent online. You can disconnect the internet after loading the page, and it'll still analyze your music just fine.

<hr />

<img width="1173" height="367" alt="image" src="https://github.com/user-attachments/assets/154f7f8c-b6bc-4b37-8e13-50c7a8459c9d" />

<img width="1127" height="577" alt="image" src="https://github.com/user-attachments/assets/6907b3f3-9156-4da7-b448-d93a99f34eb3" />

<img width="1035" height="861" alt="image" src="https://github.com/user-attachments/assets/74d800fb-e66b-44f4-a491-d3d517344857" />


# It detects crackle and pops too...
<img width="1468" height="395" alt="image" src="https://github.com/user-attachments/assets/cdc22768-15b1-4b23-89d3-0a3fe51a5f2b" />

# and excessive hiss/noise-floor caused by bad limiters or plugins
<img width="801" height="756" alt="image" src="https://github.com/user-attachments/assets/17e34ce4-034c-4d91-9f68-d08e1a74581c" />

# and 10khz sibilance for people who can't hear it
<img width="1133" height="551" alt="image" src="https://github.com/user-attachments/assets/8281f788-74c6-4b88-b4e3-0d6459ca8cb7" />
<img width="969" height="572" alt="image" src="https://github.com/user-attachments/assets/107c0440-6c7c-40f4-89d8-583fd22efaa9" />
<img width="1130" height="927" alt="image" src="https://github.com/user-attachments/assets/4789f56f-d4d4-4b60-9325-12cc6c01b0ce" />

# and also detects over-carved backing ("hollowed out")
<img width="1124" height="961" alt="image" src="https://github.com/user-attachments/assets/e1ee24dd-08f3-42ab-a34f-c3d84d74955d" />

# and you can check any metric across hundreds of songs with Batch Compare to confirm what's industry standard
<img width="1026" height="888" alt="image" src="https://github.com/user-attachments/assets/4c71d3d8-4df3-463c-8fb5-521026dc80bc" />


<hr />

# Examples of passing songs

# Indie Pop and J-Pop examples... 
<img width="2086" height="754" alt="image" src="https://github.com/user-attachments/assets/404f8815-96c0-4699-ac4e-b3123149770c" />

# Commercial release examples...
<img width="1426" height="682" alt="image" src="https://github.com/user-attachments/assets/f00bbf16-a5b8-434d-9c94-1fe803fe99fd" />
<img width="1702" height="924" alt="image" src="https://github.com/user-attachments/assets/629fa086-86cf-401b-99de-2ffa2cca9476" />
<img width="1150" height="628" alt="image" src="https://github.com/user-attachments/assets/93487f4b-8b5c-43e2-8cfe-5d13271abcc5" />
<img width="1597" height="985" alt="image" src="https://github.com/user-attachments/assets/63a03b01-c62c-45b0-9f4e-688c6ba372eb" />

# And finally objective proof that OG Waterflame had better mastering. [Waterflame's reaction](https://youtu.be/G88OdVTVtZ8)
<img width="1250" height="560" alt="image" src="https://github.com/user-attachments/assets/55c9eed6-7681-4068-a493-05037f9a6f42" />
<img width="1250" height="560" alt="image" src="https://github.com/user-attachments/assets/0a827c01-fd95-470a-85ff-6c766cffe96c" />

# And of course, ParagonX9 passes with flying colors.
<img width="1775" height="886" alt="image" src="https://github.com/user-attachments/assets/627831aa-8ea5-47db-b4bc-362706e425aa" />

# As do many other Newgrounds classics
<img width="1792" height="1430" alt="image" src="https://github.com/user-attachments/assets/8e6d4726-4c6b-47f5-8bbf-20b1a0e89f45" />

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
