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

