Running `invoke deploy` will push `bohra` to **PyPi** and to **github**, and autogeneration of the bioconda recipe.

The `bohra` [bioconda recipe](https://github.com/bioconda/bioconda-recipes/blob/master/recipes/bohra/meta.yaml) has fixed versions of `snippy` and ensures installation of `bohra` and all dependencies in a system agnostic manner.