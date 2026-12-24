# Dog Years

**Estimate your dog's age in human years.**

Dog Years is a small, standalone Android app based on a Common Lisp program I wrote several years ago after reading an article about a more realistic way to estimate a dog's age in human terms. Rather than multiplying a dog's age by seven, it accounts for the different rates at which dogs age during their first two years and thereafter.

<p align="center">
  <img src="preview.png" alt="Dog Years showing a dog aged 14 years and 6 months, equivalent to 86.5 human years" width="350">
</p>

## Beyond the seven-year rule

Dogs age faster during their first two years: 15 human years in the first, nine in the second, and five for every year thereafter, including partial years. This app provides a more realistic estimate of your dog's age in human terms.

| Dog's age interval | Equivalent human years per dog year |
| --- | ---: |
| First year | 15 |
| Second year | 9 |
| Third year onwards | 5 |

Partial years are calculated proportionally, using the appropriate rate for the current year.

For example:

| Dog's age | Human-equivalent age |
| --- | ---: |
| 6 months | 7.5 years |
| 1 year, 3 months | 17.25 years |
| 2 years | 24 years |
| 6 years | 44 years |
| 10 years | 64 years |
| 14 years, 6 months | 86.5 years |

These are estimates, not exact biological ages. The original model does not incorporate breed or weight, so neither does the app.

## The original Common Lisp program

```lisp
(defun dogs-age (years months)
  "Calculate the human age equivalent of a dog given its age in years and months."
  (let ((human-age 0))
    (cond
      ;; If the dog is less than one year old
      ((< years 1)
       (setq human-age (* (/ months 12.0) 15)))
      ;; If the dog is exactly one year old
      ((= years 1)
       (setq human-age (+ 15 (* (/ months 12.0) 9))))
      ;; If the dog is older than two years
      ((>= years 2)
       (setq human-age (+ 15
                          9
                          (* (- years 2) 5)
                          (* (/ months 12.0) 5)))))
    human-age))

(dogs-age 14 6) ; => 86.5
```

A Python implementation was subsequently written for comparison:

```python
def dogs_age(years, months):
    if years < 1:
        human_age = months * (15 / 12)
    elif years == 1:
        human_age = 15 + months * (9 / 12)
    else:
        human_age = 15 + 9 + (years - 2) * 5 + months * (5 / 12)

    return human_age

print(dogs_age(14, 6))  # 86.5
```

The Android app uses the same piecewise calculation, implemented in JavaScript in [assets/age.js](assets/age.js). The algorithm has not been altered.

## Features

- Single-screen interface with large, easy-to-use year and month controls.
- No typing or calculate button. Results update immediately.
- Press and hold either adjustment button to change values quickly.
- Months automatically carry into the next year or borrow from the previous year.
- Remembers the last selected age between sessions.
- Supports ages from birth to 30 years and 11 months.
- Displays results to a maximum of two decimal places, without unnecessary trailing zeroes.
- Works completely offline, with no advertisements, accounts or requested permissions.

The black Labrador in the interface and app icon is a small nod to Baron.

## Installation

Dog Years 1.0 is distributed as a signed Android APK for sideloading and supports Android 6.0 or newer.

1. Download the `DogYears-1.0.apk` release onto your Android phone.
2. Open the APK from your Downloads folder.
3. If prompted, allow installation from the app you used to open the file.
4. Install and launch **Dog Years**.

No internet connection is needed to use the installed app.

## Source and development

The app is built as a native Android activity containing a bundled WebView interface using HTML, CSS and JavaScript. All image assets and calculations are local.

| File or directory | Purpose |
| --- | --- |
| `assets/index.html` | User interface and interactions |
| `assets/age.js` | Original age calculation, ported to JavaScript |
| `assets/labrador.png` | Labrador illustration |
| `res/` | Android icon and theme |
| `src/` | Native Android activity |
| `tests/` | Calculation and interface tests |
| `AndroidManifest.xml` | Android app configuration |
| `build.sh` | APK build and signing script |

### Testing

```sh
node tests/test-age.js
python tests/test-ui.py
```

The calculation tests cover all 372 selectable age combinations against the original formula. The interface tests cover updating the result, carrying and borrowing months, persistence, press-and-hold controls, and responsive layouts. The signed APK was also successfully installed and tested on an Android phone.

### Building the APK

The included build script uses Java, ECJ, Android SDK Platform 35, Android build-tools, Bash and zip. Its SDK directory layout expects `ecj.jar`, `android-35/android.jar` and an `android-15/` directory containing the build-tools executables.

```sh
SDK=/path/to/sdk \
KEYSTORE=/path/to/signing.p12 \
PASS='your-signing-password' \
OUT=/absolute/path/DogYears-1.0.apk \
./build.sh
```

Use the original private signing key for an update to an existing installation. The signing key is deliberately not included in the public source.

---

Created by **ksaj**.

