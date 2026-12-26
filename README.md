# A Human Tumor Virus Recruits HSP70 Chaperone to Remodel Its Replisome on DNA

This repository indexes data associated with the manuscript. All data files are provided in HDF5 (`.h5`) format.

## How to open H5 files in LUMICKS Lakeview

<ol>
<li><strong>Install Lakeview.</strong> Download <a href="https://www.lumicks.com/documentation/lakeview">LUMICKS Lakeview</a> for Windows or macOS (Apple Silicon or Intel).</li>
<li><strong>Download a file.</strong> Under <a href="#browse-by-condition">Browse by condition</a>, expand an experimental condition and click a filename. Wait for the download to finish.</li>
<li><strong>Check the file extension.</strong> Some files have no extension. Add <code>.h5</code> to a local copy before importing it. For example, rename <code>mNLT-1</code> to <code>mNLT-1.h5</code>.</li>
<li><strong>View the kymograph.</strong> In Lakeview, create or open a project, import the <code>.h5</code> file, then select a kymograph and choose the fluorescence channel or composite view.</li>
</ol>

<details>
<summary><b>Full Lakeview instructions and troubleshooting</b></summary>

<details><summary><b>01 &nbsp; Software Requirements</b></summary><div class="instructions"><p><strong>LUMICKS Lakeview (recommended for data visualization)</strong></p>
<p>Lakeview is a graphical software application developed by LUMICKS for the visualization, organization, export, and analysis of single-molecule experimental data. No programming experience is required for routine data visualization.</p>
<p>Lakeview can be downloaded from the official LUMICKS website:</p>
<p><a href="https://www.lumicks.com/documentation/lakeview">https://www.lumicks.com/documentation/lakeview</a></p>
<p>Installers are available for:</p>
<ul>
<li>
<p>Windows</p>
</li>
<li>
<p>macOS (Apple Silicon)</p>
</li>
<li>
<p>macOS (Intel)</p>
</li>
</ul>
<p>Download and install the appropriate version for your operating system.</p></div></details>


<details><summary><b>02 &nbsp; Downloading the Raw Data</b></summary><div class="instructions"><ol>
<li>
<p>Open a condition under Browse by condition and select a filename to download it.</p>
</li>
<li>
<p>Check the filename against the experimental condition.</p>
</li>
<li>
<p>Download the file to a local directory.</p>
</li>
<li>
<p>Ensure that the download is complete before attempting to open the file.</p>
</li>
</ol>
<p>Individual files may be several gigabytes in size. Sufficient local storage space is therefore recommended.</p>
<p>The original .h5 files should be retained without modification to preserve the underlying experimental data and associated metadata.</p></div></details>


<details><summary><b>03 &nbsp; Importing Data into Lakeview</b></summary><div class="instructions"><ol>
<li>
<p>Launch Lakeview.</p>
</li>
<li>
<p>Create a new project or open an existing project.</p>
</li>
<li>
<p>Locate the data import function.</p>
</li>
<li>
<p>Navigate to the directory containing the downloaded .h5 files.</p>
</li>
<li>
<p>Select one or multiple files and import them into the project.</p>
</li>
<li>
<p>Allow Lakeview to load and organize the experimental data.</p>
</li>
<li>
<p>Select an imported file to inspect its available measurements.</p>
</li>
</ol>
<p>Depending on the original acquisition settings, individual HDF5 files may contain:</p>
<ul>
<li>
<p>Fluorescence kymographs</p>
</li>
<li>
<p>Two-dimensional confocal fluorescence scans</p>
</li>
<li>
<p>Force measurements</p>
</li>
<li>
<p>Distance measurements</p>
</li>
<li>
<p>Force&ndash;distance curves</p>
</li>
<li>
<p>Experimental markers</p>
</li>
<li>
<p>Acquisition metadata</p>
</li>
</ul>
<p>Not all measurement types are necessarily present in every file.</p></div></details>


<details><summary><b>04 &nbsp; Visualizing Fluorescence Kymographs</b></summary><div class="instructions"><p>Kymographs constitute a major component of the single-molecule data provided in this repository.</p>
<p>To visualize a kymograph:</p>
<ol>
<li>
<p>Select the desired HDF5 file within Lakeview.</p>
</li>
<li>
<p>Locate the kymograph measurement associated with the file.</p>
</li>
<li>
<p>Select the kymograph to open it in the visualization workspace.</p>
</li>
<li>
<p>Select the fluorescence detection channel or combined-channel display.</p>
</li>
<li>
<p>Adjust the display intensity and contrast as necessary.</p>
</li>
<li>
<p>Use the zoom and navigation controls to examine individual fluorescence events or regions of interest.</p>
</li>
</ol>
<p>In a typical kymograph:</p>
<ul>
<li>
<p>The horizontal axis represents elapsed acquisition time, expressed in seconds (s).</p>
</li>
<li>
<p>The vertical axis represents spatial position along the confocal scan line, expressed in micrometers (&micro;m).</p>
</li>
<li>
<p>Pixel intensity represents the fluorescence signal detected at the corresponding spatial position and time point.</p>
</li>
</ul>
<p>Persistent fluorescent signals may represent prolonged association of fluorescently labeled molecules with the DNA substrate, whereas changes in signal position or intensity may reflect molecular movement, association, dissociation, changes in oligomeric state, or photophysical processes.</p>
<p>Interpretation of individual events should be performed in conjunction with the experimental conditions and corresponding figure legends in the manuscript.</p></div></details>


<details><summary><b>05 &nbsp; Selecting Fluorescence Channels</b></summary><div class="instructions"><p>Depending on the experimental configuration, fluorescence signals may have been acquired using multiple detection channels.</p>
<p>Lakeview allows users to inspect individual fluorescence channels or visualize multiple channels simultaneously.</p>
<p>To examine individual channels:</p>
<ol>
<li>
<p>Open the desired kymograph.</p>
</li>
<li>
<p>Locate the fluorescence channel selection controls.</p>
</li>
<li>
<p>Select the channel of interest.</p>
</li>
<li>
<p>Adjust the display range for that channel.</p>
</li>
<li>
<p>Repeat for additional channels as required.</p>
</li>
</ol>
<p>For multicolor experiments, a composite display can be used to examine the spatial and temporal relationships between fluorescent signals.</p>
<p>Fluorescent labels used in this study include, where applicable:</p>
<ul>
<li>
<p>mNeonGreen</p>
</li>
<li>
<p>EGFP</p>
</li>
<li>
<p>mScarlet</p>
</li>
<li>
<p>HaloTag&ndash;JF549</p>
</li>
<li>
<p>HaloTag&ndash;JF646</p>
</li>
</ul>
<p>The assignment of individual fluorescence channels to specific proteins or fluorophores depends on the experimental configuration. Readers should consult the corresponding figure legends and Methods section rather than infer molecular identity solely from the displayed color.</p></div></details>


<details><summary><b>06 &nbsp; Adjusting Fluorescence Intensity and Contrast</b></summary><div class="instructions"><p>The default display settings may not be optimal for every dataset.</p>
<p>To improve visualization:</p>
<ol>
<li>
<p>Select the fluorescence channel of interest.</p>
</li>
<li>
<p>Locate the intensity or contrast adjustment controls.</p>
</li>
<li>
<p>Adjust the lower display limit to reduce the visibility of background fluorescence.</p>
</li>
<li>
<p>Adjust the upper display limit to visualize fluorescent signals without excessive saturation.</p>
</li>
<li>
<p>Repeat independently for additional channels when necessary.</p>
</li>
</ol>
<p>These adjustments affect the visualization of fluorescence signals and should not be interpreted as changes in the underlying raw data.</p>
<p>When comparing fluorescence intensities between experimental conditions, equivalent display ranges should be used whenever appropriate. Quantitative fluorescence measurements should be derived from the underlying numerical data rather than from contrast-adjusted screenshots.</p></div></details>


<details><summary><b>07 &nbsp; Examining Individual Molecular Events</b></summary><div class="instructions"><p>The visualization and navigation tools in Lakeview can be used to inspect individual molecular events within a kymograph.</p>
<p>Examples include:</p>
<ul>
<li>
<p>Protein association with DNA</p>
</li>
<li>
<p>Protein dissociation from DNA</p>
</li>
<li>
<p>Changes in fluorescence intensity</p>
</li>
<li>
<p>Protein movement along DNA</p>
</li>
<li>
<p>Spatial and temporal colocalization</p>
</li>
<li>
<p>Photobleaching events</p>
</li>
<li>
<p>Changes in molecular occupancy</p>
</li>
</ul>
<p>Zoom into the region of interest and inspect the relevant fluorescence channels individually and in combination.</p>
<p>The temporal and spatial calibration associated with each measurement should be used when estimating event duration or molecular position.</p>
<p>Apparent colocalization alone does not establish direct molecular interaction, and fluorescence intensity changes should be interpreted in the context of the labeling strategy, acquisition parameters, and experimental controls.</p></div></details>


<details><summary><b>08 &nbsp; Visualizing Additional Experimental Measurements</b></summary><div class="instructions"><p>Where available, Lakeview can also be used to inspect other measurements stored within the HDF5 files.</p>
<p><strong>Two-dimensional confocal scans</strong></p>
<p>Select the corresponding scan to examine the spatial distribution of fluorescence signals and the position of the DNA tether.</p>
<p><strong>Experimental markers</strong></p>
<p>Experimental markers, where available, may assist in identifying specific acquisition periods or experimental events.</p></div></details>


<details><summary><b>09 &nbsp; Exporting Images and Experimental Data</b></summary><div class="instructions"><p>Lakeview provides export functions for further visualization and analysis.</p>
<p>To export a kymograph or fluorescence image:</p>
<ol>
<li>
<p>Open the measurement of interest.</p>
</li>
<li>
<p>Select the desired fluorescence channel or composite display.</p>
</li>
<li>
<p>Adjust the visualization settings as appropriate.</p>
</li>
<li>
<p>Locate the export function.</p>
</li>
<li>
<p>Select the desired output format from the available options.</p>
</li>
<li>
<p>Save the exported file to a local directory.</p>
</li>
</ol>
<p>Available export formats and options may vary depending on the installed Lakeview version and the measurement type.</p>
<p>For quantitative analysis, use numerical data or raw image data rather than screenshots or rendered images.</p>
<p>The original HDF5 files should be retained as the primary source of experimental data.</p></div></details>


<details><summary><b>10 &nbsp; Quantitative Analysis Using Lakeview</b></summary><div class="instructions"><p>Depending on the software version and measurement type, Lakeview provides tools for fluorescence event tracking and quantitative single-molecule analysis.</p>
<p>These tools may be used to investigate:</p>
<ul>
<li>
<p>Molecular binding positions</p>
</li>
<li>
<p>Binding event durations</p>
</li>
<li>
<p>Molecular trajectories</p>
</li>
<li>
<p>Binding and dissociation kinetics</p>
</li>
<li>
<p>Diffusion characteristics</p>
</li>
<li>
<p>Spatial and temporal relationships between fluorescence signals</p>
</li>
</ul>
<p>Tracking parameters, detection thresholds, background correction procedures, and event-selection criteria should be documented when performing quantitative analysis.</p>
<p>Lakeview provides a convenient platform for independent data exploration. However, reproduction of the quantitative results reported in the manuscript requires adherence to the analysis procedures, experimental definitions, and statistical methods described in the manuscript.</p></div></details>


<details><summary><b>11 &nbsp; Alternative Data Access Using LUMICKS Pylake</b></summary><div class="instructions"><p>For users interested in programmatic access, custom analysis, or automated processing of multiple datasets, the HDF5 files can also be accessed using the LUMICKS Pylake Python package.</p>
<p>Official documentation:</p>
<p><a href="https://lumicks-pylake.readthedocs.io/en/stable/">https://lumicks-pylake.readthedocs.io/en/stable/</a></p>
<p>Pylake can be installed using pip:</p>
<p><code>python -m pip install lumicks.pylake matplotlib</code></p>
<p>The following example demonstrates how to open an HDF5 file and list the available kymographs:</p>
<pre><code>import lumicks.pylake as lk
file = lk.File("example.h5")
print(file)
print(list(file.kymos.keys()))</code></pre>
<p>To visualize the first available kymograph:</p>
<pre><code>import matplotlib.pyplot as plt
kymo = next(iter(file.kymos.values()))
kymo.plot("rgb")
plt.show()</code></pre>
<p>To access individual fluorescence channels:</p>
<pre><code>red = kymo.get_image("red")
green = kymo.get_image("green")
blue = kymo.get_image("blue")</code></pre>
<p>To inspect the spatial and temporal calibration:</p>
<pre><code>print(kymo.pixelsize_um)
print(kymo.line_time_seconds)</code></pre>
<p>To export the kymograph as a TIFF image:</p>
<pre><code>kymo.export_tiff("kymograph.tiff")</code></pre>
<p>Replace <code>example.h5</code> with the name or full path of the downloaded HDF5 file.</p>
<p>The example assumes that the selected file contains at least one kymograph. Available fluorescence channels and measurement types depend on the original acquisition configuration.</p></div></details>


<details><summary><b>12 &nbsp; Troubleshooting</b></summary><div class="instructions"><p><strong>The HDF5 file cannot be opened</strong></p>
<ul>
<li>
<p>Confirm that the file has been downloaded completely.</p>
</li>
<li>
<p>Confirm that the file retains its original .h5 extension.</p>
</li>
<li>
<p>Update Lakeview to a compatible version.</p>
</li>
<li>
<p>Attempt to access the file using Pylake if necessary.</p>
</li>
</ul>
<p><strong>The fluorescence signal appears too weak or too bright</strong></p>
<ul>
<li>
<p>Confirm that the appropriate fluorescence channel is selected.</p>
</li>
<li>
<p>Adjust the lower and upper intensity display limits.</p>
</li>
<li>
<p>Inspect individual fluorescence channels separately.</p>
</li>
</ul>
<p><strong>Lakeview is slow or unresponsive</strong></p>
<ul>
<li>
<p>Large HDF5 files may require additional time to load.</p>
</li>
<li>
<p>Import a smaller number of files at a time.</p>
</li>
<li>
<p>Close unnecessary applications to free system memory.</p>
</li>
<li>
<p>Store the downloaded files on a local drive.</p>
</li>
</ul>
<p><strong>The displayed kymograph differs from the corresponding published figure</strong></p>
<p>Published figures may contain cropped regions, adjusted display ranges, selected fluorescence channels, annotations, or other presentation-related modifications.</p>
<p>Consult the corresponding figure legend and Methods section for details.</p></div></details>


<details><summary><b>13 &nbsp; Additional Resources</b></summary><div class="instructions"><p><strong>Lakeview software and downloads</strong></p>
<p><a href="https://www.lumicks.com/documentation/lakeview">https://www.lumicks.com/documentation/lakeview</a></p>
<p><strong>Official Lakeview video tutorial</strong></p>
<p><a href="https://www.youtube.com/watch?v=3HA8-6xh30w">https://www.youtube.com/watch?v=3HA8-6xh30w</a></p>
<p>The tutorial covers data import, experimental markers, force&ndash;distance curves, confocal images, kymograph visualization, data export, and project management.</p>
<p><strong>LUMICKS Pylake documentation</strong></p>
<p><a href="https://lumicks-pylake.readthedocs.io/en/stable/">https://lumicks-pylake.readthedocs.io/en/stable/</a></p>
<p><strong>Pylake kymograph tutorial</strong></p>
<p><a href="https://lumicks-pylake.readthedocs.io/en/stable/tutorial/kymographs.html">https://lumicks-pylake.readthedocs.io/en/stable/tutorial/kymographs.html</a></p>
<p><strong>LUMICKS University</strong></p>
<p><a href="https://www.lumicks.com/documentation/university">https://www.lumicks.com/documentation/university</a></p></div></details>

</details>

## Browse by condition

Select a condition to see the individual HDF5 downloads. File counts are not replicate counts. See the figure legends for the number of kymographs analyzed.

<details>
<summary><b>LT alone</b> · 12 files</summary>

- [mNLT-1](https://zenodo.org/records/24982503/files/mNLT-1?download=1)
- [mNLT-2](https://zenodo.org/records/24982503/files/mNLT-2?download=1)
- [mNLT-3](https://zenodo.org/records/24982503/files/mNLT-3?download=1)
- [mNLT-4](https://zenodo.org/records/24982503/files/mNLT-4?download=1)
- [mNLT-5](https://zenodo.org/records/24982503/files/mNLT-5?download=1)
- [mNLT-6](https://zenodo.org/records/24982503/files/mNLT-6?download=1)
- [mNLT-7](https://zenodo.org/records/24982503/files/mNLT-7?download=1)
- [mNLT-8](https://zenodo.org/records/24982503/files/mNLT-8?download=1)
- [mNLT-9](https://zenodo.org/records/24982503/files/mNLT-9?download=1)
- [mNLT-10](https://zenodo.org/records/24982503/files/mNLT-10?download=1)
- [mNLT-11](https://zenodo.org/records/24982503/files/mNLT-11?download=1)
- [mNLT-12](https://zenodo.org/records/24982503/files/mNLT-12?download=1)

</details>

<details>
<summary><b>LT + sT</b> · 12 files</summary>

- [mNLT+sT-1](https://zenodo.org/records/24982503/files/mNLT%2BsT-1?download=1)
- [mNLT+sT-2](https://zenodo.org/records/24982503/files/mNLT%2BsT-2?download=1)
- [mNLT+sT-3](https://zenodo.org/records/24982503/files/mNLT%2BsT-3?download=1)
- [mNLT+sT-4](https://zenodo.org/records/24982503/files/mNLT%2BsT-4?download=1)
- [mNLT+sT-5](https://zenodo.org/records/24982503/files/mNLT%2BsT-5?download=1)
- [mNLT+sT-6](https://zenodo.org/records/24982503/files/mNLT%2BsT-6?download=1)
- [mNLT+sT-7](https://zenodo.org/records/24982503/files/mNLT%2BsT-7?download=1)
- [mNLT+sT-8](https://zenodo.org/records/24982503/files/mNLT%2BsT-8?download=1)
- [mNLT+sT-9](https://zenodo.org/records/24982503/files/mNLT%2BsT-9?download=1)
- [mNLT+sT-10](https://zenodo.org/records/24982503/files/mNLT%2BsT-10?download=1)
- [mNLT+sT-11](https://zenodo.org/records/24982503/files/mNLT%2BsT-11?download=1)
- [mNLT+sT-12](https://zenodo.org/records/24982503/files/mNLT%2BsT-12?download=1)

</details>

<details>
<summary><b>Photobleaching</b> · 3 files</summary>

- [PhotobleachingTest-HaloTag-JF549-sT.h5](https://zenodo.org/records/24982503/files/PhotobleachingTest-HaloTag-JF549-sT.h5?download=1)
- [PhotobleachingTest-HaloTag-JF646-sT.h5](https://zenodo.org/records/24982503/files/PhotobleachingTest-HaloTag-JF646-sT.h5?download=1)
- [PhotobleachingTest-mNeongreen-sT.h5](https://zenodo.org/records/24982503/files/PhotobleachingTest-mNeongreen-sT.h5?download=1)

</details>

<details>
<summary><b>LT D44N + sT</b> · 3 files</summary>

- [mNLTD44N+sT-1](https://zenodo.org/records/24982503/files/mNLTD44N%2BsT-1?download=1)
- [mNLTD44N+sT-2](https://zenodo.org/records/24982503/files/mNLTD44N%2BsT-2?download=1)
- [mNLTD44N+sT-3](https://zenodo.org/records/24982503/files/mNLTD44N%2BsT-3?download=1)

</details>

<details>
<summary><b>LT + sT D44N</b> · 4 files</summary>

- [mNLT+sTD44N-1](https://zenodo.org/records/24982503/files/mNLT%2BsTD44N-1?download=1)
- [mNLT+sTD44N-2](https://zenodo.org/records/24982503/files/mNLT%2BsTD44N-2?download=1)
- [mNLT+sTD44N-3](https://zenodo.org/records/24982503/files/mNLT%2BsTD44N-3?download=1)
- [mNLT+sTD44N-4](https://zenodo.org/records/24982503/files/mNLT%2BsTD44N-4?download=1)

</details>

<details>
<summary><b>LT + sT LSD</b> · 6 files</summary>

- [mNLT+sTLSD-1](https://zenodo.org/records/24982503/files/mNLT%2BsTLSD-1?download=1)
- [mNLT+sTLSD-2](https://zenodo.org/records/24982503/files/mNLT%2BsTLSD-2?download=1)
- [mNLT+sTLSD-3](https://zenodo.org/records/24982503/files/mNLT%2BsTLSD-3?download=1)
- [mNLT+sTLSD-4](https://zenodo.org/records/24982503/files/mNLT%2BsTLSD-4?download=1)
- [mNLT+sTLSD-5](https://zenodo.org/records/24982503/files/mNLT%2BsTLSD-5?download=1)
- [mNLT+sTLSD-6](https://zenodo.org/records/24982503/files/mNLT%2BsTLSD-6?download=1)

</details>

<details>
<summary><b>VER-155008</b> · 3 files</summary>

- [LT+sT+Ver155008-1](https://zenodo.org/records/24982503/files/LT%2BsT%2BVer155008-1?download=1)
- [LT+sT+Ver155008-2](https://zenodo.org/records/24982503/files/LT%2BsT%2BVer155008-2?download=1)
- [LT+sT+Ver155008-3](https://zenodo.org/records/24982503/files/LT%2BsT%2BVer155008-3?download=1)

</details>

<details>
<summary><b>MAL3-101</b> · 5 files</summary>

- [LT+sT+MAL3-101-1](https://zenodo.org/records/24982503/files/LT%2BsT%2BMAL3-101-1?download=1)
- [LT+sT+MAL3-101-2](https://zenodo.org/records/24982503/files/LT%2BsT%2BMAL3-101-2?download=1)
- [LT+sT+MAL3-101-3](https://zenodo.org/records/24982503/files/LT%2BsT%2BMAL3-101-3?download=1)
- [LT+sT+MAL3-101-4](https://zenodo.org/records/24982503/files/LT%2BsT%2BMAL3-101-4?download=1)
- [LT+sT+MAL3-101-6](https://zenodo.org/records/24982503/files/LT%2BsT%2BMAL3-101-6?download=1)

</details>

<details>
<summary><b>MKT-077</b> · 5 files</summary>

- [LT+sT+MKT-077-1](https://zenodo.org/records/24982503/files/LT%2BsT%2BMKT-077-1?download=1)
- [LT+sT+MKT-077-2](https://zenodo.org/records/24982503/files/LT%2BsT%2BMKT-077-2?download=1)
- [LT+sT+MKT-077-3](https://zenodo.org/records/24982503/files/LT%2BsT%2BMKT-077-3?download=1)
- [LT+sT+MKT-077-4](https://zenodo.org/records/24982503/files/LT%2BsT%2BMKT-077-4?download=1)
- [LT+sT+MKT-077-5](https://zenodo.org/records/24982503/files/LT%2BsT%2BMKT-077-5?download=1)

</details>

<details>
<summary><b>Other files</b> · 14 files</summary>

- [GFP-1](https://zenodo.org/records/24982503/files/GFP-1?download=1)
- [GFP-2](https://zenodo.org/records/24982503/files/GFP-2?download=1)
- [mNsT+LTmS-1](https://zenodo.org/records/24982503/files/mNsT%2BLTmS-1?download=1)
- [mNsT+LTmS-2](https://zenodo.org/records/24982503/files/mNsT%2BLTmS-2?download=1)
- [mNsT+LTmS-3](https://zenodo.org/records/24982503/files/mNsT%2BLTmS-3?download=1)
- [mNsT+LTmS-4](https://zenodo.org/records/24982503/files/mNsT%2BLTmS-4?download=1)
- [mNsT+LTmS-5](https://zenodo.org/records/24982503/files/mNsT%2BLTmS-5?download=1)
- [mNsT+LTmS-6](https://zenodo.org/records/24982503/files/mNsT%2BLTmS-6?download=1)
- [sTGFP-1](https://zenodo.org/records/24982503/files/sTGFP-1?download=1)
- [sTGFP-2](https://zenodo.org/records/24982503/files/sTGFP-2?download=1)
- [sTGFP-3](https://zenodo.org/records/24982503/files/sTGFP-3?download=1)
- [sTGFP-4](https://zenodo.org/records/24982503/files/sTGFP-4?download=1)
- [sTGFP-5](https://zenodo.org/records/24982503/files/sTGFP-5?download=1)
- [sTGFP-6](https://zenodo.org/records/24982503/files/sTGFP-6?download=1)

</details>
