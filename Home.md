# RnmrQuant1D User Interface

**Application dedicated to 1D proton NMR quantification, including peak fitting and based on external calibration using standard spectra**

## Upload step

<br>

<img width="800" alt="slide 1" src="https://github.com/user-attachments/assets/ea9a5d06-e088-4e07-ae2a-1752ad4537dc" />

**1** - The workflow requires two input files: a _ZIP_ file containing raw NMR spectra (i.e. [FIDs](https://en.wikipedia.org/wiki/Free_induction_decay)), and a file describing the contents of the ZIP archive and specifying which samples should be included. The application currently supports NMR spectra acquired using instruments from [Bruker](https://en.wikipedia.org/wiki/Bruker), [Varian/Agilent](https://en.wikipedia.org/wiki/Varian,_Inc.) and [JEOL](https://en.wikipedia.org/wiki/JEOL).

<br>

<img width="700" alt="slide 2" src="https://github.com/user-attachments/assets/67eb4fcf-5019-451d-a0a3-5611775a52af" />

**2** - The ZIP file must contain the raw NMR spectra for the samples, as well as those intended for calibration. The latter are only required if quantification is to be performed. The default supported archive format is the standard [ZIP](https://en.wikipedia.org/wiki/ZIP_(file_format)) format (_.zip_), which is universally compatible with _Windows, Linux and macOS_. The [7-Zip](https://www.7-zip.org/) format (_.7z_) is also supported, provided that the corresponding software is installed. This is already the case in the _Docker_ image.

<br>

<img width="800" alt="slide 3" src="https://github.com/user-attachments/assets/6bd961f0-21f9-4959-9313-e33e5364b4d7" />

**3** - The sample description file must follow a specific structure:

* **Integration only:** at least 2 columns (_Spectrum, Samplename_), plus one additional column (_EXPNO_) if the spectra were acquired using a _Bruker_ instrument.
* **Quantification:** 2 additional columns (_TYPE_ and _F_dilution_) are required, giving a total of 4 columns for _Varian/Agilent_ and _JEOL_ spectra, or 5 for _Bruker_ spectra.

To make this file easier to create, a template can be generated automatically based on the contents of the _ZIP_ file and the default configuration.

<br>

<img width="750" alt="slide 4" src="https://github.com/user-attachments/assets/f8cb18ba-cc73-42cb-b362-dd956278bcc4" />

**4** - The default configuration can be accessed using _Ctrl Q_ or _Ctrl M_. It contains the default dilution factor and the values to be entered in the _TYPE_ column according to the type of spectrum: _`Sample`_ for samples, _`QC`_ for quality control spectra, and _`QS`_ for quantification standard or reference spectra.

These values should be adjusted before exporting the template file. Once the template has been exported, any changes to the _TYPE_ column must follow this naming convention. In the _F_dilution_ column, the actual values determined during pH adjustment (i.e. [Titration](https://en.wikipedia.org/wiki/Titration)) can be entered for each sample. Use 0 for QC and QS spectra, or leave the default value unchanged.

<br>

<img width="750" alt="slide 5" src="https://github.com/user-attachments/assets/8bedb729-9458-4a5f-8351-f14223f4b9f3" />

**5** - The sample description file, once updated, can then be selected as an input file.

The following sections focus on the complete workflow, including calibration. For integration only, simply select the _Only integration_ option to bypass the calibration step. The integration step that follows is almost identical to the one used for quantification.

For integration only, there is no need to provide a sample description file if all the spectra contained in the _ZIP_ archive are to be included in the process.

<br>

<img width="800" alt="slide 6" src="https://github.com/user-attachments/assets/d6a35aff-4bbc-4070-bb07-805ad747ee0b" />

**6** - Once the NMR spectra and the _ZIP_ file have been imported, the main workflow can begin. The first tab, _`Samples`_, displays the list of all selected samples, together with additional columns:

* _Pulse_: the pulse sequence used to acquire the NMR spectrum.
* _Frequency_: the NMR spectrometer's operating frequency, in MHz, at which the spectrum was acquired.
* _Size_: the number of points in the spectrum in the frequency domain.

All NMR spectra must have the same frequency and the same number of points to ensure consistency throughout the processing workflow.

For _Pulse_ sequences, one or more sequences may be provided for a given sample.

<br>

## Calibration step

<br>

<img width="800" alt="slide 7" src="https://github.com/user-attachments/assets/e7536b75-ffd8-4737-b830-1fb2959219c6" />

**7** - The next step is calibration, which is required to perform quantification. This functionality is available in the _`Calibration`_ tab.

First, select the desired _Pulse_ sequence, then choose the [calibration profile](https://github.com/djacob65/RnmrQuant1D/wiki/2%E2%80%90QC%E2%80%90QS). The profile can be viewed by clicking the _View_ button.

You can download the profile to your computer, modify it, and then import it as an _external profile_.

The _CV_ threshold — [Coefficient of Variation](https://en.wikipedia.org/wiki/Coefficient_of_variation), expressed as a percentage — defines the maximum allowed variation in the _PULCON_ factor for a given spectrum. Note that the _CV_ calculated for an individual spectrum is generally higher than the _CV_ calculated across a series of calibration spectra. This threshold helps exclude spectra that are poorly phased or affected by other acquisition issues.

When the reference peak at 0 ppm is present, its full width at half maximum must not exceed the value specified in the configuration (_Ctrl Q_), which is _1 Hz_ by default. Otherwise, the spectrum (_QC_ or _QS_) will be excluded.

<br>

<img width="800" alt="slide 8" src="https://github.com/user-attachments/assets/07e51200-7e1a-44cf-a48d-4574f17a8df6" />

**8** - Once processing has been started, each _QC/QS_ spectrum is processed. This may take anywhere from a few seconds to one minute, depending on the number of spectra to be processed.

<br>

<img width="800" alt="slide 9" src="https://github.com/user-attachments/assets/5203b17d-0cd6-493c-a78b-927af77ff8ca" />

**9** - Once calibration is complete, a table displays the _PULCON_ factor values for each region and each spectrum, according to its type (_QC_ or _QS_), together with the mean value calculated across all spectra of the same type. The _CV_ is also calculated and displayed as a percentage.

<br>

<img width="800" alt="slide 10" src="https://github.com/user-attachments/assets/e552776f-8a34-41dd-bba5-e61b83240e1f" />

**10** - The fitting curve for the estimated standard quantities in the _QC_ spectra is displayed, along with the R2 value, which indicates the quality of the fit. Ideally, the slope should be close to _1_ and the intercept close to _0_.

To improve the fit — and therefore the calibration and the _PULCON_ factor value — you can try selecting the _Peak fitting_ checkbox to see whether it produces better results. You can also try selecting _first order phasing_ if this improves the phasing of the spectra and consequently the quality of the fit.

<br>

## Quantification step

<br>

<img width="800" alt="slide 11" src="https://github.com/user-attachments/assets/37bc4458-dfe2-43cd-a980-0d222ed2646c" />

**11** - Once calibration has been completed and validated, the _`Quantification`_ tab provides access to the settings required to perform the full quantification calculation.

First, select the [quantification profile](https://github.com/djacob65/RnmrQuant1D/wiki/3%E2%80%90Quantification-profile). This profile defines the list of compounds to be quantified. The _Invert selection_ button reverses the current compound selection, making it easy to select only the compounds you want. You can also type the first few letters of a compound and select it from the list, if it is available.

The sample list contains the samples displayed in the _Samples_ tab that have the appropriate pulse sequence and are identified as _Samples_ only. A checkbox allows you to specify a [regular expression](https://en.wikipedia.org/wiki/Regular_expression) to select only the samples you want.

<br>

<img width="800" alt="slide 12" src="https://github.com/user-attachments/assets/91044109-fb80-4772-93c7-a8a307191d38" />

**12** - As with the calibration profile, you can view the quantification profile by clicking the _View_ button.

You can download the profile to your computer, modify it, and then import it as an _external profile_.

<br>

<img width="800" alt="slide 13" src="https://github.com/user-attachments/assets/60ee6657-19ec-429f-b51f-bf8fba7cb0e6" />

**13** - Once processing has started, a progress bar appears to indicate the status of the operation. Depending on the number of samples and compounds, processing may take several minutes or even tens of minutes. Please be patient.

Processing can be accelerated by assigning more _CPUs_ (_Ctrl Q_). However, processing time does not decrease in direct proportion to the number of _CPUs_ assigned.

You can interrupt the ongoing process using the _Stop_ button. This allows you to view the results for samples that have already been processed. If you wish to resume the process, simply click the _Reset_ button, then uncheck the _Reset_ box that appears below the _Launch Quantification_ button. Only the samples that have not yet been processed will be handled. Otherwise, all samples — regardless of whether they have already been processed or not — will be processed in their entirety.

Please note that the settings cannot be changed while processing is in progress or after it has finished. To change them, you must click _Reset_, which will cause the existing results to be lost.

<br>

<img width="800" alt="slide 14" src="https://github.com/user-attachments/assets/c3a7369b-f227-4cac-9d0c-f449e7b74f5b" />

**14** - Once processing has finished or has been stopped, you can export a workbook containing all the results.

<br>

## Spectra viewer

<br>

<img width="800" alt="slide 15" src="https://github.com/user-attachments/assets/2315d7da-b20a-4494-97d3-25453175389b" />

**15** - Likewise, once processing has finished or has been stopped, the _`Spectra viewer`_ tab allows you to view spectra annotated with the targeted compounds, region by region.

Expanding the _Settings_ section provides access to a range of display options.

<br>

<img width="800" alt="slide 16" src="https://github.com/user-attachments/assets/a11882a4-a0f0-47ae-bf04-76c3511a48ec" />

**16** - In particular, you can display a table of the peaks belonging to the targeted compounds, as well as all other peaks, which can also be displayed on the graph. This allows you to view both the original spectrum and its corresponding baseline correction.

<br>

<img width="700" alt="slide 17" src="https://github.com/user-attachments/assets/01a97fb9-cc38-4c19-ab8f-0f79af05521f" />

**17** - From the peak table, you can determine the central value and the distance in Hz between two peaks simply by selecting them in the table.

<br>

## Export RData file

<br>

<img width="800" alt="slide 18" src="https://github.com/user-attachments/assets/03170da5-2d17-4ae9-8398-2b662c844b20" />

**18** - Finally, you can export an RData file containing all the spectral data, including the original spectra, the spectra resulting from _peak fitting_, the peak table, the assignments of the targeted compounds, and so on.

The _RData_ file also contains the _R_ code from the _RnmrQuant1D_ package. This means that you can regenerate all the plots from the _R_ console without having to install the R packages on your computer. An example script is provided as a starting point for your own work.

See the [Output data structure](https://github.com/djacob65/RnmrQuant1D/wiki/5%E2%80%90Output-data-structure) page for more information on the structure of the _`rq1d`_ object.

<br>