# A iOS take on club membership check

A small iOS project (Swift) for this. Checks members at the door of a private club.

A capture at entry is matched to the member photo; staff get a manual fallback on a miss.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Getting started

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Notes

The engine calls are slow enough that they should never run on the main queue.

## Related

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

This is example code, not production. Tune the thresholds before shipping.
