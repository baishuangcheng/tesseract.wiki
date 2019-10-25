# Introduction
Tesseract 4.00 takes a few *days* to a couple of
*weeks.*

# Hardware-Software Requirements
As for running Tesseract 4.0.0, it is useful, but not essential to have a multi-core (4 is good)
machine, with OpenMP and Intel Intrinsics support for SSE/AVX extensions.
Basically it will still run on anything with enough memory, but the higher-end
your processor is, the faster it will go. No GPU is needed. (No support.) Memory
use can be controlled via the --max_image_MB command-line option, but you are
likely to need at least 1GB of memory over and above what is taken by your OS.

# Training Text Requirements

For Latin-based languages, the existing model data provided has been trained on
about [400000 textlines spanning about 4500
fonts](https://github.com/tesseract-ocr/tesseract/issues/654#issuecomment-274574951).
For other scripts, they have still been
trained on a similar number of textlines.

Note that it is beneficial to have more training text and make more pages
though, as neural nets don't generalize as well and need to train on something
similar to what they will be running on. 

# Overview of Training Process

The overall training process is similar to [training 3.04](TrainingTesseract).

Conceptually the same:

1.  [Prepare training
    text.](https://github.com/tesseract-ocr/tesseract/issues/654#issuecomment-274574951)
1.  Render text to image + box file. (Or create hand-made box files for existing
    image data.)
1.  Make unicharset file. (Can be partially specified, ie created manually).
1.  [Make a starter traineddata from the unicharset and optional dictionary
     data.](#creating-starter-traineddata)
1.  Run tesseract to process image + box file to make training data set.
1.  Run training on training data set.
1.  Combine data files.

The key differences are:

*   The boxes only need to be at the *textline level.* It is thus *far easier*
    to make training data from existing image data.
*   The .tr files are replaced by .lstmf data files.
*   Fonts *can and should be mixed freely* instead of being separate.
*   The clustering steps (mftraining, cntraining, shapeclustering) are replaced
    with a single slow lstmtraining step.

The training cannot be quite as automated as the training for 3.04 for several
reasons:

*   The slow training step isn't good to run from the middle of a script as it
    can be restarted if stopped, and it is hard to tell automatically when it is
    finished.
*   There are multiple options for how to train the network (see above).
*   The language models and unicharset are allowed to be different from those
    used by base Tesseract, but don't have to be.
*   It isn't necessary to have a base Tesseract of the same language as the
    neural net Tesseract.

## Generate the unicharset file

Tesseract’s unicharset file contains information on each symbol (unichar) the Tesseract OCR engine is trained to recognize.

Currently, generating the `unicharset` file is done in two steps using these commands: `unicharset_extractor` and `set_unicharset_properties`.

**NOTE:** The `unicharset` file must be regenerated whenever `inttemp`, `normproto` and `pffmtable` are generated (i.e. they must **all** be recreated when the box file is changed) as they have to be in sync.

For more details about the `unicharset` file format, see [this appendix](#the-unicharset-file-format).

### unicharset_extractor

Tesseract needs to know the set of possible characters it can output. To generate the `unicharset` data file, use the `unicharset_extractor` program on the box files generated above:

```
unicharset_extractor lang.fontname.exp0.box lang.fontname.exp1.box ...
```

### set\_unicharset\_properties

*New in 3.03*

This tool, together with a set of data files, allow the addition of extra properties in the unicharset, mostly sizes obtained from fonts. 

```
training/set_unicharset_properties -U input_unicharset -O output_unicharset --script_dir=training/langdata
```

`--script-dir` should point to a directory containing the relevant .unicharset file(s) for your training character set. These can be downloaded from [https://github.com/tesseract-ocr/langdata](https://github.com/tesseract-ocr/langdata)).

After running `unicharset_extractor` and `set_unicharset_properties`, you should get a `unicharset` file with all the fields set to the right values, like in this [example](#an-example-of-the-unicharset-file).

## The font\_properties file

Now you need to create a `font_properties` text file. The purpose of this file is to provide font style information that will appear in the output when the font is recognized.

Each line of the `font_properties` file is formatted as follows:
`fontname` `italic` `bold` `fixed` `serif` `fraktur`  
where `fontname` is a string naming the font (no spaces allowed!), and `italic`, `bold`, `fixed`, `serif` and `fraktur` are all simple `0` or `1` flags indicating whether the font has the named property.

**Example**:

```
timesitalic 1 0 0 1 0
```

The `font_properties` file will be used by the `shapeclustering` and `mftraining` commands.

When running `mftraining`, each `fontname` field in the [*.tr file](#the-tr-file-format) must match an `fontname` entry in the `font_properties` file, or `mftraining` will abort.

**Note**: There is a default [font_properties](https://raw.githubusercontent.com/tesseract-ocr/langdata/master/font_properties) file, that covers 3000 fonts (not necessarily accurately) located in the langdata repository.

