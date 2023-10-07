Want to build your own YouTubeRebornPlus IPA?

I will guide you through the process for all the YouTube Reborn users out there!

## Building with GitHub Actions
1. To build the IPA easily without a computer, you need to obtain a YouTube IPA. I have one to help you with the app building process. Here's the IPA you can use: [YouTube-v18.39.1.ipa](https://www.dropbox.com/scl/fi/v5ru5vs1cfmz8uga0pvpy/YouTube-v18.39.1.ipa?rlkey=1yx0liub6cj2jqry4gcewtjmw&dl=1). Please note that it only builds with YouTube Reborn v4.0.9 currently, as there is no pre-built DEB file for YouTube Reborn v4.2.1.

<details>
<summary>Build with the latest YouTube Reborn version</summary>

To use the latest Reborn version, there are a few additional steps. First, go to the `Makefile` and remove the code `Tweaks/Reborn/Library/MobileSubstrate/DynamicLibraries/YouTubeReborn.dylib` on `line 15`. Then, use this IPA for app building: [YouTube.Reborn.4.2.1.ipa](https://github.com/arichorn/YouTube-Reborn/releases/download/v4.2.1/YouTube.Reborn.4.2.1.ipa) (it's YouTube v18.34.5 IPA but injected with the Updated YouTube Reborn tweak).

</details>

2. To build the YouTubeRebornPlus IPA using GitHub Actions, you need to fork this repository. After forking, go to the repository settings of your forked repository. Then, navigate to the Actions settings and go to General > Actions > General. Scroll down and check if "Read and Write permissions" are enabled. If not, enable it; otherwise, you won't be able to build any IPAs.

3. Now, with all that done, the last step is to go to the Actions tab in your forked version of this repository. You should see "Build and Release YouTubeRebornPlus" - click on it. Then, click on "Run Workflow" which should be noticeable. Enter the IPA link mentioned above under "The direct URL to the decrypted YouTube IPA". Also, provide the version "18.39.1" under "The version of YouTube". Once you've completed these steps, click on "Run Workflow".

4. You're done! You have successfully built your IPA using GitHub Actions. You can find it either in the "Releases" tab or in the "Artifacts" under "Actions > Build and Release YouTubeRebornPlus #[Number]" tab.

I hope this helps you all out! Happy building!