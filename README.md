# Take Riff samples

Sample projects that the Take Riff app lists and downloads on demand.

- `index.json` lists every sample; `index.json.sig` is its Ed25519 signature.
  The app checks the signature before it trusts the index.
- `covers/` holds each sample's card picture.
- The project archives are attached to this repository's Releases as `.trs`
  files, sealed so that only Take Riff opens them.

Published with `scripts/dev/publish_samples.py` in the Take Riff repository.
