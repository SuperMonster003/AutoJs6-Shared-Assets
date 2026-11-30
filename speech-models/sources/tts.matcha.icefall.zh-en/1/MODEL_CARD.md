# Matcha-TTS Chinese and English

Catalog model `tts.matcha.icefall.zh-en`, version code 1. Kind `tts`, model type `matcha`.

- Languages: zh, en.
- Sample rate: 16000 Hz.
- Speakers: 1.
- License expression: `Apache-2.0 AND GPL-3.0-or-later`; commercialUse: `unknown`.
- Upstream assets: `tts-models/matcha-icefall-zh-en.tar.bz2`, `vocoder-models/vocos-16khz-univ.onnx`.

## Origin

Acoustic model and vocoder by dengcunqin, https://modelscope.cn/models/dengcunqin/matcha_tts_zh_en_20251010 (Apache-2.0 on its model card), packaged by k2-fsa for sherpa-onnx; `model-steps-3.onnx` (SHA-256 `524286bf...`) and `vocos-16khz-univ.onnx` (`b599142a...`) equal the publisher's files. It is the female voice fine-tuned from https://modelscope.cn/models/dengcunqin/matcha_tts_zh_en (Apache-2.0), which was trained with the icefall recipe egs/baker_zh/TTS (Matcha-TTS) on mixed Chinese and English speech. espeak-ng-data is compiled eSpeak NG data (GPL-3.0-or-later) from the fork https://github.com/csukuangfj/espeak-ng used by sherpa-onnx.

## Training data

Not named. The publisher only says that the data is mixed Chinese and English. Because the training data and its licenses cannot be looked up, the model fails the catalog gate of decision D124 of 3-Macaw Speech; the maintainer took it as an exception on 2026-11-30 (plugin roadmap D235, D236), with commercialUse `unknown` and the notice key `speech_model_license_unknown_data`, which tells users that the training data is not disclosed. Plugins that do not know this key show the generic unknown-license notice.

## Why it is recommended

The maintainer chose it by ear from twelve candidates on 2026-11-30 as the default Chinese voice (plugin roadmap D235). Measured with sherpa-onnx 1.13.8 on twelve Chinese sentences read back by SenseVoice: character error rate 0.0% and 0.8% in two runs (AISHELL-3 speaker 0 9.9% and 12.1%, MeloTTS 2.9% and 1.3%, Matcha zh-baker 1.2% and 1.7%), loudness -17.9 LUFS (AISHELL-3 speaker 0 -27.9, MeloTTS -29.2). On a Sony G8441 (Snapdragon 835) it loads in about 3.8 seconds and synthesizes in 0.20 to 0.23 of the audio length (4 threads). With release 4 it is the only recommended text-to-speech model; the recommended marks of `tts.vits.icefall.zh-aishell3` and `tts.vits.melo.zh-en` are removed.

## Repacked contents

Everything of the matcha archive (acoustic model, lexicon, tokens, the three Chinese rule FSTs, the upstream README and espeak-ng-data) plus vocos-16khz-univ.onnx, the vocoder the publisher requires.

## Known limits

Single speaker, 16 kHz. The tokens for quotation marks, dashes and the ellipsis are read as extra syllables, so 3-Macaw Speech 1.6.4 and newer remove or replace them before synthesis; older plugins read them. Other symbols (`*`, `#`, `/`, `%`) are read as English words. English words inside Chinese sentences are less clear than with MeloTTS (character error rate of a mixed sentence 0.16 on average over eight runs, once 0.38).

## License files

- `LICENSE`
- `LICENSE-espeak-ng-data`

The license audit with evidence links is `speech-models/audits/license-audit-v4.json`. The exact installed files and digests are recorded in `source.json`.
