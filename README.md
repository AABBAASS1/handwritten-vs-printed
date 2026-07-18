# Handwritten or printed?

After doing the "is it a bird?" exercise from fast.ai lesson 1, the course tells you to pick your own two categories and build a classifier. I went with handwritten text vs. printed text — partly because I thought it would be harder than birds vs. forests, since both categories are just dark marks on light paper.

The notebook (`notebooks/handwritten_or_printed.ipynb`) searches DuckDuckGo for photos of handwritten and printed pages, downloads and resizes them, then fine-tunes a resnet18 for 3 epochs. At the end it predicts on a cursive handwriting sample it grabbed earlier. Some of the downloaded URLs are dead or blocked, so there's a bit of retry logic around the image downloads that wasn't in the original bird version.

Runs fine on a free Colab or Kaggle GPU in a few minutes. You need fastai and ddgs installed, and internet access enabled in the runtime since it pulls its own training data.

The bird classifier this is based on is in my other repo.
