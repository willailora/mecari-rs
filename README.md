# mecari-rs

An unofficial, pure-Rust port of the inference of [Mecari](https://github.com/google/mecari), Google's Japanese pronunciation
and pitch-accent predictor. It is not affiliated with or endorsed by Google.

- **Same output as the C++.** On 30,978 inputs, the tokens, offsets, readings, semiotic classes, flags and accents are
  identical to google/mecari at 00416d6 run through [pymecari](https://github.com/ayutaz/pymecari) 0.3.0, with
  `mecari_prons_pitch.bin` of models-20261217: 23,978 sentences (111 written for numbers, dates, money, URLs, Latin and
  other scripts, 292 notices of AI coding tools, 17,575 of the CC0 corpus of [chibi-tts](https://github.com/simulacra-inc/chibi-tts),
  6,000 from an app's documentation) and 7,000 lines that mix kana, kanji, Latin, digits, symbols, emoji and other scripts at
  random, 4,000 of them made with a seed the port never saw.
- **Pure Rust.** No C or C++, no ICU at run time, `#![forbid(unsafe_code)]`. Dependencies: unicode-normalization,
  unicode-segmentation and caseless.
- **As fast as the C++.** On an Intel Core i9-14900K, one thread, the 17,575 corpus sentences take 2.3 ms each
  (pymecari 2.4 ms); loading the model takes 182 ms (pymecari 88 ms) and the process holds 51 MiB after it (pymecari 49 MiB).

## Use

```toml
[dependencies]
mecari-rs = "0.1"
```

The library's name is `mecari`. The model is not in the package: download `mecari_prons_pitch.bin.xz` from
[Mecari's release models-20261217](https://github.com/google/mecari/releases/tag/models-20261217) and decompress it
(`xz -d`); the crate reads the uncompressed `.bin`.

```rust
use mecari::{Analyzer, Model};

fn main() -> Result<(), mecari::Error> {
    let model = Model::load("mecari_prons_pitch.bin")?; // share one Model between threads
    let analyzer = Analyzer::new(&model);              // one Analyzer per thread
    let analysis = analyzer.analyze("東京は晴れです。")?;
    for token in &analysis.tokens {
        for part in &token.parts {
            println!("{} {} {:?}", token.surface, part.pron, part.accent);
        }
    }
    Ok(())
}
```

- `Analysis.normalized`: the text after Mecari's normalization and rewriting.
- `Token`: `surface`; `start`..`end` in the input and `norm_start`..`norm_end` in `normalized`, counted in Unicode
  scalar values (half-open); `semiotic`, Mecari's class name for numbers, dates, money and the like (`INTEGER`,
  `DATE_YMD`, `RATIO`, ...); `parts`.
- `Part`: `pron`, the pronunciation in hiragana (with a prons model, long vowels as ー and the particles は, へ and を as
  わ, え and お); `special`, true for a pause (`sil-…`), a mark not spoken (`∅`) or no reading (`*`); `foreign`, read
  from a foreign script; `accent`, `Some((phrase_start, accent_type))` where `accent_type` is the mora of the part after
  which the pitch falls (0 for none).
- A sentence with no complete reading gives its normalized text and no tokens, as the C++ does.

## Scope

Ported: input normalization and rewriting (NormalizeAndRewrite), analysis of plain text (Analyze: the lexicon, unknown
words, numbers, dates, times, money, fractions, ratios, counters, URLs, romaji and foreign scripts, the lattice's
features and Viterbi) and the pitch-accent decoder (PredictAccents). Not ported: training, corpus tools, forced
readings, user dictionaries and the pronunciation aligner. The other released models (readings, readings_pitch, prons,
tenji) share the format but have not been checked.

ICU's transliteration of other scripts to Latin is a table generated from ICU 72.1 data with the context rules the
checks needed (Greek, Cyrillic, Hangul, Han, katakana). Strings outside what was checked may differ from the C++.

## Checking

- `MECARI_MODEL=path/to/mecari_prons_pitch.bin cargo test -- --ignored` compares 411 sentences with pymecari's answers
  (`tests/data`: the 111 written ones and 300 of the CC0 corpus) and checks broken model files.
- `cargo run --release --example dump -- <model> <sentences.txt> <out.jsonl>` writes the analysis of each line;
  `tools/compare.py` compares it with the same JSON Lines written from pymecari, and `tools/benchmark.py` times both.
- `tools/generate_latin.py` regenerates `src/data/latin.bin` from Windows's ICU; it is not a build step.

[chibi-tts-server](https://github.com/willailora/chibi-runtime) uses it to read text for chibi-tts.

## License

Apache License 2.0 ([LICENSE](LICENSE)). [NOTICE](NOTICE) names the works this is ported from or based on (google/mecari,
google/subako-nlp, mecari-zig, FarmHash) and the Unicode data in `src/data`. For the model files, see Mecari's release.

## 日本語

Google の [Mecari](https://github.com/google/mecari)（日本語の読みと高低アクセントを当てる C++）の、読む部分を純粋な Rust に移したものです。
Google の公式のものではありません。公開のモデル（models-20261217 の `mecari_prons_pitch.bin`）をそのまま読み、
C++（pymecari 0.3.0）と 30,978 文で区切り・読み・アクセントが全部同じでした。1 文 2.3 ms（i9-14900K・1 スレッド）。
モデルは同梱していないので、Mecari のリリースから落として展開してください。

## Support

If this is useful to you: [Ko-fi](https://ko-fi.com/ailorawill) · [itch.io](https://willlive.itch.io/displaydeck)
