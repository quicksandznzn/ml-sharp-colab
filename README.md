# SHARP for Google Colab

Turn a single JPG or PNG photo into a 3D Gaussian splat scene with [Apple’s SHARP model](https://github.com/apple-aiml-research/ml-sharp).

[Open the notebook in Google Colab](https://colab.research.google.com/github/quicksandznzn/ml-sharp-colab/blob/main/SHARP_Colab.ipynb)

## Run the notebook

Choose **Runtime → Change runtime type** in Colab and select a GPU. Run steps 1–5, then choose the downloads you want.

1. **Install SHARP.** Run the installation cell once per session.
2. **Check the installation.** The prediction command prints its supported options.
3. **Upload one photo.** Select a JPG or PNG from your computer.
4. **Generate the scene.** The first run downloads the model weights. When prediction finishes, the cell prints the output path and file size.
5. **Generate and play the MP4.** In 5a, SHARP loads the PLY and renders a camera move. The progress bar counts completed frames and may stay at zero during the first CUDA build. Once the MP4 is ready, run 5b to play it.
6. **Download the PLY file.** Open it in a viewer that supports 3D Gaussian splatting.
7. **Download the MP4 video.** Save the color video shown in step 5. You can skip step 6 for a video-only download.

For another photo, repeat steps 3–5 in the same session. Download any scenes you want to keep before the runtime is deleted.
