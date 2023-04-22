# Results

The linked pages contain a lot of images and might be slow to load depending on your Internet bandwidth.

Results were obtained in different settings identified by a suffix, e.g. `ComplexB8`, where:
-   `Simple` would stand for the simple feature extraction, similar to the code in [`eval_knn.py`][simple],
-   `Complex` stands for the complex feature extraction, similar to the code in [`eval_linear.py`][complex],
-   `B8` for ViT-B/8: the `Base` architecture with patch resolution `8`.

## Similar games

-   for each game, find [the 10 most similar games](Benchmark-top100) based on vertical store banners,

## Unique games

Results linked below were obtained in the setting `ComplexB8`:
-   for each unique game, display [the 1 most similar game](Unique-Games) based on vertical store banners,
-   a [grid of unique games](Grid-of-Unique-Games).

[simple]: <https://github.com/facebookresearch/dino/blob/main/eval_knn.py>
[complex]: <https://github.com/facebookresearch/dino/blob/main/eval_linear.py>
