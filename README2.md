run the following

```
$USER="jessicali9530"
$DATASET="celeba-dataset"
docker compose exec app bash -c "cd /app/data/ && kaggle datasets download -d $USER/$DATASET && echo 'Unzipping...' && unzip -q -o /app/data/$DATASET.zip -d /app/data/$DATASET && rm /app/data/$DATASET.zip && echo '🚀 Done!'"
```

since i'm running this on windows, which does not have bash installed.

Do it for every single kaggle dataset.


faces => jessicali9530 celeba-dataset (1.33 GB)  (Ch3 - VAE)
bricks => joosthazelzet lego-brick-images (1 GB)  (Ch4 - GAN)
recipes => hugodarwood epirecipes (11.3 MB)  (Ch5 - Autoregressive)
flowers => nunenuh pytorch-challange-flower-dataset (330 MB) (Ch6 - Diffusion)
wines => zynicide wine-reviews (50.9 MB) (Ch9 - transformers)

----------------

https://github.com/Kaggle/kaggle-api

https://www.kaggle.com/docs/api


----------------------
download_bach_cello_data - (Ch11 - music generation)
download_bach_chorale_data - (Ch11 - music generation)


