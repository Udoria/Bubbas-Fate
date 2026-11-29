# Bubba's Fate

![Abravañt - Bubba's Fate](Cover.png)

### Generative Music System — Abravañt

*Bubba's Fate* is a generative music system developed in Pure Data by Behrang Hakami and released under the artist name **Abravañt** on **Udoria**.

The album marks Abravañt's return after nearly twelve years of inactivity, as well as the debut release of Udoria.

## About the Project

*Bubba's Fate* explores the gradual descent into chaos brought about by the suppression of one's natural instincts.

The composition was created using a generative music system programmed in Pure Data. Rather than relying on a fixed arrangement, the system generates musical material through programmed processes, allowing the composition to evolve over time.

The project is available in two forms: as a **mastered digital album on [Bandcamp](https://udoria.bandcamp.com/album/bubba-s-fate)**, capturing one realization of the generative composition, and as an **open-source Pure Data system here on GitHub**, allowing others to explore, modify, and generate their own realizations of the work.

The source code is made publicly available to encourage further experimentation, modification, and exploration of generative music.

## Requirements

**Recommended software:**
- plugdata version 0.9.3 or later

**Required libraries:**
- ELSE
- Cyclone

Both ELSE and Cyclone are included with plugdata, making it the recommended environment for running the system without additional library installations.

The patch can also be opened in standard Pure Data, provided the required external libraries are installed and configured correctly.

## Installation & Usage

1. Download the repository using **Code → Download ZIP** or clone it using Git.
2. Extract the downloaded files.
3. Install plugdata (version 0.9.3 or later).
4. Open the Bubba's Fate patch in plugdata.
5. Enable DSP if nessesary (most likely not).
6. Wait a few moments and the system will start playing itself.
7. Press the button on the right side to open the patch an see how the system is built.

The system can be explored, modified, and recorded to produce different realizations of the composition.

## Credits & Acknowledgements

**Generative system and composition:**  
Behrang Hakami (Abravañt)

**Reverb implementation:**  
Bryan Lake (Sound Author) — *Nouveau Plate Reverb*

**Original reverb algorithm:**  
Jon Dattorro — *Effect Design, Part 1: Reverberator and Other Filters* (1997), Journal of the Audio Engineering Society, Vol. 45, No. 9, pp. 660–684.

The reverb implementation used in this project was developed by Bryan Lake and is based on Jon Dattorro's plate reverberation algorithm.

Special thanks to Bryan Lake for granting permission to use his implementation in this project.

## License

The original generative system code by Behrang Hakami is released under the **MIT License**.

You are free to use, modify, and redistribute the original code, including for commercial purposes, provided that the applicable copyright and licence notices are retained.

Bryan Lake's *Nouveau Plate Reverb* implementation is included with permission and is acknowledged separately. Its inclusion does not automatically place Bryan's original work under the MIT License.

See the `LICENSE` file for the full licensing terms covering the original code.

**Please note:** The MIT licence applies to the source code, not to the officially released album recordings or artwork.

## About Udoria

Udoria is an independent record label focusing on experimental music, sound art, ambient, noise, and drone.

Through our GitHub repositories, we share the generative music systems behind our releases as open-source projects.
