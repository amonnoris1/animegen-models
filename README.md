# AnimeGen model downloads

Verified mirrors of the pretrained model files used by AnimeGen. Model files are published as GitHub Release assets; this Git repository contains attribution, source records, checksums and license notices.

## Downloads

The first model release is models-v1. Each installed model preserves the original upstream filename, byte count and SHA-256 checksum. The large Anything XL Lightning GGUF is split into two transport parts; concatenate them in order to recover the original file. AnimeGen reassembles the parts automatically and checks the complete model before installation.

See MODEL-SOURCES.json for original download sources and checksums. Release checksums and public download URLs are published after every asset has been verified.

## Attribution and licenses

Model copyrights and licenses remain with the original authors and contributors. This mirror does not claim authorship or relicense the models. The model files have not been retrained or changed. Splitting a file changes its download packaging only.

- **ReV Animated:** model by s6yx; MNN conversion and quantization by Mouserat. CreativeML Open RAIL-M applies. The original and conversion model cards are preserved under NOTICES/.
- **Anything V3:** Anything V3 model family; GGUF conversion distributed by mzwing. The app's upstream catalog identifies CreativeML Open RAIL-M. The GGUF repository does not publish a model card or additional license file.
- **Anything LCM:** Anything/LCM model variant; GGUF conversion distributed by mzwing. The app's upstream catalog identifies CreativeML Open RAIL-M. The GGUF repository does not publish a model card or additional license file.
- **Anything XL Lightning:** Anything XL model family and Lightning variant; GGUF conversion distributed by mzwing. The Anything XL model card identifies Fair AI Public License 1.0-SD; the SDXL-Lightning upstream publishes CreativeML Open RAIL++-M. Both relevant notices and license texts are included. The GGUF repository does not publish a model card or additional license file.

Full license texts, including their use restrictions and downstream notice requirements, are preserved under LICENSES/. Original upstream notices are preserved under NOTICES/. Users and redistributors must comply with the applicable model terms. These licenses apply to model files; no license for a separate application is granted here.
