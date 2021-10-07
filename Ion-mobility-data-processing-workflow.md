# Supported formats

* Vendor formats:
*
    * .tdf (Native Bruker LC-IMS-MS and MALDI-IMS-MSI format)
*
    * .tsf (Native Bruker MALDI-IMS-MS (single shot) format)
* .mzML
*
    * Created via [MSConvert](https://proteowizard.sourceforge.io/download.html) from native Bruker
      data
*
    * Created via [MSConvert](https://proteowizard.sourceforge.io/download.html) from native Waters
      data

**Note**: mzML via MSConvert from Agilent raw data can be imported, but certain restrictions might
hinder processsing workflows due to the nature of the raw data format.


***

# Background information and terminology

Since ion mobility spectrometry (IMS) resolved data is more complex due to the additional dimension
when compared to regular LC-MS data, some terms shall be clarified before going into details of the
processing steps.

## Mobility separation and data format

Ion mobility separation usually occurs on the millisecond timescale, fitting nicely in-between
liquid chromatography (LC) (few seconds per chromatographic peak) and mass spectra acquisition of
TOF instruments (several micro seconds). Therefore, the mobility dimension can be resolved by
acquiring multiple spectra during a mobility separation (e.g. 1000 spectra per 100 ms). This leads
to multiple mass spectra acquired at one IMS accumulation. Thus, at one retention time, multiple
spectra are acquired.

## Frames and Mobility Scans

During one IMS accumulation and separation, multiple mass spectra are acquired to resolve the
mobility dimension. All mass spectra acquired during one mobility separation are termed "_mobility
scans_" in MZmine. The agglomerate of all mobility scans for one IMS accumulation are called "_
frame_". All _mobility scans_ of a single _frame_ can be summed, to represent a single mass spectrum
as in classic LC-MS.

## Mobilograms

A "_mobilogram_" represents the intensity of an m/z or m/z range along the mobility axis. A _
mobilogram_ may be build from multiple frames and summed or built from a single frame.

![mobilogram](https://raw.githubusercontent.com/mzmine/mzmine_documentation/master/images/imsworkflow/mobilogram.png)

## Ion mobility traces

An "_ion mobility trace_" basically represents a mobility resolved extracted ion chromatogram (EIC).

![trace](https://raw.githubusercontent.com/mzmine/mzmine_documentation/master/images/imsworkflow/trace.png)

***

# Raw data processing

## Raw data import

As any other data format, ion mobility data can be imported via the main menu **Raw data methods →
Raw data import**. Note that multiple .tdf data folders can be dropped into the
**MS data (advanced)** dialog. The Bruker TDF import can only select a single folder. When using
the **MS data (advanced)** dialog, inexperienced users should deactivate the direct mass detection
steps, since they alter the raw data on the import. Mass detection is then performend, when the
scans are loaded and only peaks above the noise level are imported.

Alternatively, you can simply drag & drop the raw data into the raw data list of the main window.

![grafik](https://user-images.githubusercontent.com/37407705/136391336-5722d04c-91c0-4c77-88db-00325e8ff41b.png) ![grafik](https://user-images.githubusercontent.com/37407705/136391465-c61eece6-0720-459f-8b2b-511021d7a058.png)

## Mass detection

The mass detection steps perform noise filtering (by a threshold) and centroiding of profile raw
data. Native Bruker raw data is already centroided, therefore the centroid mass detector should be
used. Waters .mzML raw data might come as profile data, which requires a different mass detector
such as **exact mass**.

The mass detection is launched via **Raw data methods → Mass detection → Mass detection** ([1] in
the figure). In the dropdown menu [2], an applicable mass detector should be chosen and configured
via the **Setup** button [2]. By selecting the _Show preview_ checkbox, a scan can be selected to
adjust the noise level. Note that a mobility scan should be selected to determine the noise level.
However, the same noise level will be applied to frames, too.

The output of the mass detection step, can be referred to as **mass list**, since it will only
contain a list of selected m/z values.

![Mass detection](https://raw.githubusercontent.com/mzmine/mzmine_documentation/master/images/imsworkflow/massdetection.png)

### Setting the noise level

Choose the noise level to detect (= red dot) actual peaks but filter out detector noise. The
detector noise is usually determined by a lot of signals of the same intensity.

## Mobility scan merging

If a .mzML file is imported, the merged frame spectrum must be created via the **File merging →
Mobility scan merging** module. This is required to gain access to MZmine's regular LC-MS
functionality. This step uses the centroided and thresholded data produced by
the [mass detection](#Mass-detection)
step.

**This step is not required when importing native Bruker .tdf or .tsf data from .d folders.**
When importing native Bruker data, a merged spectrum for the frame is created automatically by the
vendor library.

# Feature detection workflows

Ion mobility data can be processed in MZmine 3 in two ways. The first few steps are different for
the two workflows.

1. LC-IMS-MS workflow via **Ion mobility trace builder / Recursive IMS builder**
    - directly build ion mobility traces (rt and mobility dimension)
    - smoothing (optional)
    - resolve retention time dimension
    - smoothing (optional)
    - resolve mobility dimension
    - smoothing (optional)
2. Regular LC-MS workflow via **ADAP Chromatogram builder and IMS expander**
    - build extracted ion chromatograms (rt dimension) from frame spectra
        - requires merged frame spectra (see [mobility scan merging](#Mobility-scan-merging))
    - smoothing (optional)
    - resolve retention time dimension
    - expand features into mobility dimension
    - smoothing (optional)
    - resolve mobility dimension
    - smoothing (optional)

While these lists might seem fairly similar, there are some differences in the processing approach.
The LC-IMS-MS workflow builds ion mobility traces from the data in the mobility scans, whilst the
LC-MS workflow builds EICs from the summed frames. Imagine setting the noise level to 200 and occurs
in 15 mobility scans with an intensity of 180 and in 20 with > 200, but the ion mobility trace
builder required at least 25 data points. At the same time, the ADAP chromatogram builder was set to
a minimum highest intensity of 1000 in a frame, which might have been reached due to summed
intensities.  
Since intensities are summed to build frames, the LC-MS workflow can be more sensitive to less
abundant compounds whilst the LC-IMS-MS workflow will directly detect ion mobility traces and be
less susceptible to noise. For .mzML data, this might not make a significant impact, because the
frame is built from the thresholded mass list. This means that the main impact on sensitivity for
low intense compounds is made by the user's noise level selection. However, for native Bruker raw
data, the summed frame is automatically built via the functionality of the vendor library without
the user's influence. Therefore, the more low abundant compounds might be detected, if the LC-MS
workflow is chosen.

## LC-IMS-MS workflow

### Ion mobility trace builder

![](https://raw.githubusercontent.com/mzmine/mzmine_documentation/master/images/imsworkflow/featuretable.png)

### Smoothing in retention time dimension (optional)

![](https://raw.githubusercontent.com/mzmine/mzmine_documentation/master/images/imsworkflow/smoothingdialog.png)

### Resolving in retention time dimension

![](https://raw.githubusercontent.com/mzmine/mzmine_documentation/master/images/imsworkflow/chromatogramresolving.png)

### Smoothing  in mobility dimension (optional)

![](https://raw.githubusercontent.com/mzmine/mzmine_documentation/master/images/imsworkflow/mobilitysmoothing.png)

### Resolving in mobility dimension

![](https://raw.githubusercontent.com/mzmine/mzmine_documentation/master/images/imsworkflow/mobilityresolving.png)

### Smoothing in rt and mobility dimension (optional)
