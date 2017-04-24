All ADSM Release versions can be found on the [ADSM Releases](https://github.com/NAVADMC/ADSM/releases) page.

Your current version number is visible in the Setting Panel in ADSM:

![](https://raw.githubusercontent.com/NAVADMC/ADSM/gh-pages/images/update_button.png)

The version number is broken into four parts by periods: SimulationMajor.SimulationMinor.UIRelease.UIMinor/Beta.

  1. Simulation Major Version is only ever changed when there is a fundamental difference in what the simulation is modeling.
  1. Simulation Minor Version changes when there is a new feature available in the simulation, such as Vaccination Triggers, Vaccination Rings, or Within Unit Prevalence.
  1. UI Release Version changes when there is an update to the UI, offering easier user interaction that is still compatible with older simulation files without any change. Each Release Version has a download available on the GitHub Release page.
  1. UI Minor/Beta Version is the last digit and offers minor updates as the development process continues to fix UI quirks, release bug fixes or change UI layout.
  
Note that this does mean that the first two digits can advance without resetting the last two digits.  
A progression could be 3.3.4.5 -> 3.4.4.5.

The Master/Beta Branch will always be the first into a new UIRelease version.  
After pushing a Stable release, the next set of new feature work will bump the UIRelease version and reset the UIMinor version in the master branch (3.3.4.5 -> 3.3.5.0).  
Once work in master is deemed ready for release, Stable is bumped to the latest UIRelease.UIMinor version that we have been working on in master; meaning Stable won't see 3.3.5.1, 3.3.5.2... and so on but go directly to the current state of Master (3.3.5.8).





