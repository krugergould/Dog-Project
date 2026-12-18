# Dog-Project

A convolutional neural network (CNN) project for classifying dog breeds from photos, started in 2018 for Udacity's CNN dog breed classifier project.

## Status: placeholder, no code yet

This repository does not yet contain the project's code. As committed, it holds only:

- `README.md` (this file)
- `index.html`, a landing page that explains the project idea and its status

The Jupyter notebook, model code, trained weights and any requirements file have not been uploaded. There is nothing to install or run yet, and there are no results to report.

## What the project is about

The goal is a dog breed classifier: given a photo, predict which breed is shown. The usual approach for this kind of project is:

1. **Preprocess** each image: resize it to the network's input size and normalise the pixel values.
2. **Extract features with convolution layers**: early layers respond to edges and textures, deeper layers to ears, snouts and coat patterns.
3. **Classify**: a final dense layer with softmax gives a probability for each breed, and the highest is the prediction.

Training a CNN from scratch on a few thousand dog photos tends to give low accuracy, because many breeds look alike. Transfer learning, which fine-tunes a network already trained on ImageNet, is the standard way to do much better. This describes the technique in general, not results from this repo.

## Landing page

[`index.html`](index.html) gives a one-page overview of the project and its status.

## To finish the repo

To make this a runnable portfolio project, add:

- The notebook, with its outputs kept so readers can see results without running it.
- A `requirements.txt` (or `environment.yml`) with the framework and versions used.
- Instructions for downloading the dog image dataset. Do not commit the dataset itself, as it is large.
- If the trained weights are needed, a link to them or a GitHub release, rather than a large file in git history.
- Test accuracy on the held-out set, and a few example predictions, in this README.
