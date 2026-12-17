# Acoustic L<sub>n</sub> Percentile & Compliance Estimator

**User Manual, Mathematical Reference & Field Operations Guide**

## 1. Overview & Purpose

The **Acoustic L<sub>n</sub> Percentile & Compliance Estimator** (`index.html`) is a single-file browser application designed for environmental acoustic engineers, Environmental Impact Assessment (EIA/ESHIA) field teams, and Health, Safety, and Environment (HSE) practitioners.

When an integrating Sound Level Meter (SLM) records summary energy and extreme descriptors (L<sub>Aeq</sub>, L<sub>Amax</sub>, and L<sub>Amin</sub>) without logging statistical exceedance histograms, this application:

1. **Estimates Statistical Percentiles (L<sub>n</sub>):** Computes L<sub>A05</sub>, L<sub>A10</sub>, L<sub>A50</sub>, L<sub>A90</sub>, and L<sub>A95</sub> from the measured L<sub>Aeq</sub>, L<sub>Amax</sub> and L<sub>Amin</sub> using one of three selectable methods: a **Field-calibrated** model fitted to typical 10-minute survey readings (default), the **L<sub>max</sub>-ratio report convention**, or the original **Gaussian / Tippett d<sub>2</sub>(N)** model (Section 3). Any averaged logging duration *T* (in minutes) and time-weighting response (**Slow** 1.0 s or **Fast** 0.125 s) is supported.

2. **Evaluates Environmental Compliance:** Compares measured L<sub>Aeq</sub> against location- and land-use-specific Daytime and Nighttime thresholds under **NESREA**, **FMEnv / EGASPIN**, **WHO Community Noise Guidelines**, or **Custom Site-Specific Limits**, generating signed margin values (&Delta;) and clear **COMPLIANT** / **EXCEEDANCE** flags.

3. **Captures Device GPS Coordinates:** Fetches real-time `Latitude`, `Longitude`, and horizontal accuracy from mobile or desktop location services, with optional manual decimal-degree entry and batch CSV coordinate passthrough.

4. **Persists Field Data Offline:** Automatically saves configuration preferences and logged stations in browser `localStorage` so field sessions survive mobile browser reloads or restarts without requiring internet access.

## 2. Installation & Offline Mobile Setup

Because the entire calculation engine, regulatory database, and user interface reside inside a single HTML file (`index.html`), no server, compiler, or installation is required.

> **Internet note:** the page loads its styling (Tailwind CSS) and fonts from public CDNs, so it needs an internet connection when it is opened. All calculations, GPS capture and data storage run locally in the browser, and no measurement data is sent anywhere.

### Desktop Usage (Windows, macOS, Linux)

1. Open the hosted link, or save `index.html` to any local folder or USB field drive.

2. Double-click the file to open it in Google Chrome, Microsoft Edge, Mozilla Firefox, or Apple Safari.

### Mobile Field Usage (Android & iOS)

1. Open the hosted link (recommended, because GPS works over HTTPS), or transfer `index.html` to your mobile device.

2. Open the file in Chrome (Android) or Safari (iOS).

3. Open the browser menu and select **Add to Home screen** to launch the tool like an app. Open it once while you have signal before going to site.

> **Mobile GPS Permission Note:** Some mobile browsers restrict access to `navigator.geolocation` when an HTML file is opened directly from local storage (`file://`). If browser security blocks automatic GPS on a local file, serve the file over `localhost` or HTTPS, or type decimal-degree coordinates directly into the `Latitude` and `Longitude` fields.

## 3. Mathematical & Acoustic Methodology

### 3.0 Choosing an L<sub>n</sub> Estimation Method

The **L<sub>n</sub> Estimation Method** selector (Mode 1) and the **L<sub>n</sub> Method** batch default (Mode 2, or an optional `Method` CSV column) choose how percentiles are generated:

| Method | What it reproduces | Uses |
| :--- | :--- | :--- |
| **Field-calibrated** (default) | Typical 10-min station readings from a field survey (Table 1 of *Typical noise reading.pdf*, 2020) | L<sub>Aeq</sub>, L<sub>Amax</sub>, L<sub>Amin</sub>, T, weighting |
| **L<sub>max</sub>-ratio convention** | The 2021 typical-readings table (Table 2), to within 0.1 dB | L<sub>Amax</sub> only |
| **Gaussian / Tippett** | Theoretical normal-distribution model (Sections 3.1–3.4) | L<sub>Aeq</sub>, L<sub>Amax</sub>, L<sub>Amin</sub>, T, weighting |

#### Field-calibrated model

Fitted by least squares to the 18 physically consistent stations of the 2020 table (AQN15, AQN16 and AQN17C1 were left out: in those rows L<sub>Aeq</sub> is below L<sub>Amin</sub> or below L<sub>A90</sub>, which cannot happen in a measured record). With R = L<sub>Amax</sub> &minus; L<sub>Amin</sub> and S = (L<sub>Aeq</sub> &minus; L<sub>Amin</sub>) / R, each percentile sits at a fraction *p* of the measured range:

> **p<sub>n</sub> = c<sub>0</sub> + c<sub>1</sub>&middot;S + c<sub>2</sub>&middot;min(R, 35)** &nbsp;&nbsp;&rarr;&nbsp;&nbsp; **L<sub>An</sub> = L<sub>Amin</sub> + clamp(p<sub>n</sub>, 0, 1)&middot;R**

| Percentile | c<sub>0</sub> | c<sub>1</sub> (S) | c<sub>2</sub> (R, dB) |
| :--- | ---: | ---: | ---: |
| L<sub>A05</sub> | 0.4152 | 0.8759 | &minus;0.0070 |
| L<sub>A10</sub> | 0.2671 | 0.9584 | &minus;0.0057 |
| L<sub>A50</sub> | &minus;0.2282 | 1.0431 | 0.0045 |
| L<sub>A90</sub> | &minus;0.4816 | 1.0443 | 0.0095 |
| L<sub>A95</sub> | &minus;0.5257 | 1.0508 | 0.0103 |

* **Duration / weighting:** the calibration data are 10-minute averages, taken as Slow weighting (N = 600). For any other T or weighting, the spread of each percentile about L<sub>A50</sub> is scaled by d<sub>2</sub>(600) / d<sub>2</sub>(N), which is 1 at the reference.
* **Physical limits:** results are kept within [L<sub>Amin</sub>, L<sub>Amax</sub>], in order, and below the energy ceiling L<sub>An</sub> &le; L<sub>Aeq</sub> &minus; 10&nbsp;log<sub>10</sub>(n/100) (for example L<sub>A90</sub> &le; L<sub>Aeq</sub> + 0.46 dB).
* **Range cap:** the calibration ranges run from 5.6 to 33.2 dB, so R is capped at 35 dB in the formula and a note is shown when R is wider.
* **Accuracy on the 2020 table (all 20 valid rows, 10 min Slow):** mean absolute error 0.95 / 1.02 / 1.76 / 2.63 / 2.65 dB for L<sub>A05</sub> / L<sub>A10</sub> / L<sub>A50</sub> / L<sub>A90</sub> / L<sub>A95</sub>, against 0.98 / 1.01 / 2.21 / 3.55 / 3.79 dB for the Gaussian model. On the 18 calibration rows alone: 0.8 / 0.8 / 1.3 / 2.0 / 2.0 dB.

#### L<sub>max</sub>-ratio report convention

In the 2021 typical-readings table every percentile is a fixed fraction of L<sub>Amax</sub>:

> **L<sub>A05</sub> = 0.995&middot;L<sub>Amax</sub>, L<sub>A10</sub> = 0.990&middot;L<sub>Amax</sub>, L<sub>A50</sub> = 0.950&middot;L<sub>Amax</sub>, L<sub>A90</sub> = 0.910&middot;L<sub>Amax</sub>, L<sub>A95</sub> = 0.905&middot;L<sub>Amax</sub>**

This reproduces all 21 rows of that table to within 0.1 dB (rounding). Because it ignores L<sub>Aeq</sub> and L<sub>Amin</sub>, it puts L<sub>A95</sub> below the measured L<sub>Amin</sub> whenever L<sub>Amax</sub> &minus; L<sub>Amin</sub> is under 9.5 % of L<sub>Amax</sub> (10 of the 21 rows), and it can put L<sub>A50</sub> or L<sub>A90</sub> above the level the measured L<sub>Aeq</sub> allows (14 of the 21 rows fail one of these checks). The app does not clamp these values (so they match the convention) but flags such rows in the diagnostic note and batch table. Use it only where a report must follow that convention.

The Gaussian / Tippett model is described below.

### 3.1 Effective Sample Count (N)

For an averaged measurement duration *T* (minutes) and effective sampling interval &Delta;t determined by the SLM time weighting (&Delta;t = 1.0 s for **Slow**; &Delta;t = 0.125 s for **Fast**), the effective sample size is:

> **N = max(2, round(60 &times; T / &Delta;t))**

For example, a 5-minute measurement yields N = 300 samples under **Slow** weighting and N = 2,400 samples under **Fast** weighting.

> **Assumption:** N is a *nominal* count that treats one reading per time constant as independent. Real environmental noise is correlated over longer timescales (vehicle pass-bys, plant cycles), so the true number of independent samples is usually smaller. Because d<sub>2</sub> grows only slowly with N, this changes σ by less than about 10 % (for example, halving N from 300 to 150 raises σ by about 9 %), but it is one reason the outputs are screening estimates.

### 3.2 Tippett's Exact Expected Range Factor d<sub>2</sub>(N)

Rather than relying on asymptotic approximations that introduce bias for short or moderate field runs (N < 1,000), the engine evaluates Tippett's exact expected normal range integral via 1,600-step midpoint quadrature over z from &minus;8 to +8:

> **d<sub>2</sub>(N) = &int;<sub>&minus;8</sub><sup>8</sup> [ 1 &minus; &Phi;(z)<sup>N</sup> &minus; (1 &minus; &Phi;(z))<sup>N</sup> ] dz**

where &Phi;(z) is the standard normal cumulative distribution function:

> **&Phi;(z) = 0.5 &times; [ 1 + erf(z / &radic;2) ]**

Representative values computed by the engine include d<sub>2</sub>(180) &approx; 5.42 (3 min Slow), d<sub>2</sub>(300) &approx; 5.76 (5 min Slow), d<sub>2</sub>(600) &approx; 6.18 (10 min Slow) and d<sub>2</sub>(2,400) &approx; 6.97 (5 min Fast). These agree with published tables of the expected normal range (e.g. d<sub>2</sub>(100) = 5.015, d<sub>2</sub>(1,000) = 6.483) to four decimal places.

### 3.3 Standard Deviation (&sigma;), Median (L<sub>A50</sub>), and Percentiles (L<sub>An</sub>)

Assuming sound levels (in dB) follow an approximately Gaussian distribution during the measurement window, the energy average satisfies L<sub>Aeq</sub> = L<sub>A50</sub> + (ln 10 / 20)&sigma;<sup>2</sup> &approx; L<sub>A50</sub> + 0.115&sigma;<sup>2</sup>, which gives:

> **&sigma; = (L<sub>Amax</sub> &minus; L<sub>Amin</sub>) / d<sub>2</sub>(N)**
>
> **L<sub>A50</sub> = L<sub>Aeq</sub> &minus; 0.115 &times; &sigma;<sup>2</sup>**
>
> **L<sub>A10</sub> = L<sub>A50</sub> + 1.2816 &times; &sigma;** &nbsp;&nbsp;|&nbsp;&nbsp; **L<sub>A90</sub> = L<sub>A50</sub> &minus; 1.2816 &times; &sigma;**
>
> **L<sub>A05</sub> = L<sub>A50</sub> + 1.6449 &times; &sigma;** &nbsp;&nbsp;|&nbsp;&nbsp; **L<sub>A95</sub> = L<sub>A50</sub> &minus; 1.6449 &times; &sigma;**

### 3.4 Physical Bound Clamping & Skewness Diagnostics

Every estimated percentile is constrained to respect physical measurement bounds and monotonic ordering:

> **L<sub>Amin</sub> &le; L<sub>A95</sub> &le; L<sub>A90</sub> &le; L<sub>A50</sub> &le; L<sub>A10</sub> &le; L<sub>A05</sub> &le; L<sub>Amax</sub>**

To alert the user when transient or impulsive peaks distort normality, the app computes the dimensionless skewness ratio S:

> **S = (L<sub>Aeq</sub> &minus; L<sub>Amin</sub>) / (L<sub>Amax</sub> &minus; L<sub>Amin</sub>)**

* **Balanced / Near-Gaussian (0.35 &le; S &le; 0.58):** Acoustic energy is evenly distributed around the midpoint.

* **Moderate Skew (0.58 < S &le; 0.65 or S < 0.35):** Intermittent peaks or quiet background dominance slightly shift L<sub>Aeq</sub> away from the midpoint.

* **High Positive Skew (S > 0.65):** Brief, high-energy impulsive events dominate L<sub>Aeq</sub>; Gaussian screening estimates should be verified with directly logged SLM percentile histograms.

## 4. Regulatory Standards & Environment Thresholds

Compliance evaluation compares measured L<sub>Aeq</sub> against the applicable Daytime or Nighttime permissible limit (L<sub>limit</sub>):

> **&Delta; = L<sub>Aeq</sub> &minus; L<sub>limit</sub>**

* **COMPLIANT (&Delta; &le; 0):** Measured L<sub>Aeq</sub> is within the regulatory threshold (flagged as *Approaching Limit* when 0 &le; L<sub>limit</sub> &minus; L<sub>Aeq</sub> &le; 2.0 dB(A)).

* **EXCEEDANCE (&Delta; > 0):** Measured L<sub>Aeq</sub> exceeds the permissible threshold by +&Delta; dB(A).

### 4.1 NESREA (Nigeria Noise Standards & Control Regulations)

| Zone Code | Environment / Land-Use Description | Daytime Limit (dB(A)) | Nighttime Limit (dB(A)) |
| :--- | :--- | :---: | :---: |
| **Zone A** | Hospital, convalescence home, home for the aged, sanatorium, institutes of higher learning, conference rooms, public library, environmental or recreational sites | 45.0 | 35.0 |
| **Zone B** | Residential buildings | 50.0 | 35.0 |
| **Zone C** | Mixed Residential with Commercial & Entertainment | 55.0 | 45.0 |
| **Zone D** | Residential + Industry / Small-Scale Production + Commerce | 60.0 | 50.0 |
| **Zone E** | Industrial (outside perimeter fence) | 70.0 | 60.0 |

Source: National Environmental (Noise Standards and Control) Regulations 2009, S.I. No. 35, First Schedule, Table I. Limits are L<sub>Aeq</sub> averaged over the period: **Day 06:00–22:00, Night 22:00–06:00**. Places of worship, entertainment venues, construction sites and factories/workshops have their own tables in the same Regulations and are not covered by these zones.

### 4.2 FMEnv / EGASPIN (Nigeria Occupational Noise Exposure Limit)

| Location Category | Environment Description | Daytime Limit (dB(A)) | Nighttime Limit (dB(A)) |
| :--- | :--- | :---: | :---: |
| **Occupational 8-hr (workers)** | Occupational work area: 8-hour worker exposure | 90.0 | 90.0 |

Source: FMEnv *Guidelines and Standards for Environmental Pollution Control in Nigeria*, Chapter 4, Table 4.2 (90 dB(A) for an 8-hour working period; impulsive noise not to exceed 140 dB(A) peak), and EGASPIN ("Noise levels for unprotected ears shall not exceed 90 dBA for 8 hours working period").

> **Scope:** this is a **worker exposure** limit. It applies to the daily 8-hour exposure (L<sub>EX,8h</sub>), so a short-sample L<sub>Aeq</sub> comparison is only a screening check. It is **not** a community or boundary limit: use NESREA or WHO for those. In batch mode, a row marked `FMENV` whose `Environment` is not a work area (for example "Community boundary") is flagged as an invalid row instead of being compared with 90 dB(A), unless an explicit `Limit_dBA` is given. For comparison, NESREA 2009 Table II sets 85 dB(A) for 8 hours in factories and workshops.

### 4.3 WHO Community Noise Guidelines

| Category | Environment Description | Daytime Limit (dB(A)) | Nighttime Limit (dB(A)) |
| :--- | :--- | :---: | :---: |
| **Hospital Ward (indoor)** | Hospital ward rooms, indoor | 30.0 | 30.0 |
| **Dwelling / Bedroom (indoor)** | Dwelling indoors (day) / bedroom (night) | 35.0 | 30.0 |
| **Outdoor Moderate** | Outdoor Living Area — Moderate Annoyance | 50.0 | 40.0 |
| **Outdoor Serious Annoy.** | Outdoor Living Area — Serious Annoyance | 55.0 | 45.0 |
| **Industrial / Traffic** | Industrial / Commercial Traffic | 70.0 | 70.0 |

Source: WHO *Guidelines for Community Noise* (1999), Table 4.1; the 40 dB night value for outdoor moderate annoyance follows the WHO *Night Noise Guidelines for Europe* (2009). Hospital-ward and dwelling/bedroom values are **indoor** values, so they should not be compared directly with outdoor measurements.

### 4.4 Custom Site-Specific Limit

Selecting **Custom Site-Specific Limit** unlocks direct numeric inputs for custom Daytime and Nighttime thresholds in dB(A) (defaulting to 55.0 dB(A) Day / 45.0 dB(A) Night).

## 5. Operating Modes & Field Workflow

### 5.1 Mode 1: Single-Station Manual Entry

1. **Enter Station Metadata & Optional GPS:**
   * Type the **Station ID / Location Name** (e.g., `STN-01 North Perimeter Gate`).
   * Tap **Fetch Device GPS** to capture current `Latitude`, `Longitude`, and horizontal accuracy (&plusmn;m), or type coordinates manually. Enable **Auto-refresh GPS after logging each station** when walking between survey points.

2. **Input Meter Readings:**
   * Enter L<sub>Aeq</sub>, L<sub>Amax</sub>, and L<sub>Amin</sub> in dB(A) (must satisfy L<sub>Amin</sub> &le; L<sub>Aeq</sub> &le; L<sub>Amax</sub>).
   * Choose the **L<sub>n</sub> Estimation Method** (Field-calibrated by default; see Section 3.0).
   * Select a duration preset (`3 min`, `5 min`, `10 min`, `15 min`; default 10 min) or type any custom duration T > 0, then select **Slow (1.0 s)** or **Fast (0.125 s)**.

3. **Select Regulatory Context:**
   * Choose the **Regulatory Standard**, **Environment / Land-Use Location Zone**, and **Daytime / Nighttime** period.

4. **Review Results & Log Station:**
   * Inspect the **Compliance Banner**, L<sub>A90</sub>, L<sub>A10</sub>, and L<sub>A50</sub> cards, secondary statistical strip (L<sub>A05</sub>, L<sub>A95</sub>, Range R, &sigma;, d<sub>2</sub>(N), N), and visual acoustic distribution bar with its dashed regulatory limit marker.
   * Tap **Copy Summary** for instant clipboard sharing or **Log Station to Session** to save the record into the persistent **Field Session Log**.

5. **Energy-Mean Summary Across Stations (optional):**
   * After logging several stations (e.g. `STN-01` … `STN-n`), tick **Energy-Mean Summary** on the Field Session Log. A highlighted **Summary (n=…)** row is added. Each column is treated as set out in Ahmadu (2026), *Energy Mean Noise Calculation* ([doi:10.5281/zenodo.24472853](https://doi.org/10.5281/zenodo.24472853)):

     | Column | Summary statistic | Why |
     | :--- | :--- | :--- |
     | L<sub>Aeq</sub> | Energy mean, **L&#772; = 10&nbsp;log<sub>10</sub>[&Sigma;&nbsp;T<sub>i</sub>&middot;10<sup>L<sub>i</sub>/10</sup> / &Sigma;&nbsp;T<sub>i</sub>]** | L<sub>Aeq</sub> is itself an energy average (§4.1) |
     | L<sub>A05</sub>–L<sub>A95</sub> | Energy mean of the per-station estimates, marked *descriptive* | Averaging percentiles does not give a true percentile of the combined record; that needs the raw time series (§4.4) |
     | L<sub>Amax</sub> | Highest value (worst case) | An energy mean of maxima is not a maximum (§4.2) |
     | L<sub>Amin</sub> | Arithmetic mean, with the range in the footnote | An energy mean of minima is dominated by the highest minimum (§4.3) |

   * **Duration weighting:** when the stations' averaged durations T<sub>i</sub> differ, the energy means are weighted by duration (note's Equation 2) and the row says *duration-weighted*. When all durations are equal, the formula reduces to the plain energy mean 10&nbsp;log<sub>10</sub>[(1/n)&nbsp;&Sigma;&nbsp;10<sup>L<sub>i</sub>/10</sup>].
   * If all stations share one limit, the energy-mean L<sub>Aeq</sub> is checked against it (COMPLIANT / EXCEEDANCE); otherwise the row shows **MIXED LIMITS**.
   * The setting is shared with Mode 2 and remembered between visits. While it is on, **Export Session CSV** adds a `SUMMARY (n=…)` row whose `Skew_Diagnostic` cell states the statistic used for each column.

### 5.2 Mode 2: Batch CSV Upload & Multi-Station Processor

1. **Configure Batch Fallback Defaults:**
   * Set default **L<sub>n</sub> Method**, **Standard**, **Environment / Zone**, **Period**, **Duration**, and **Weighting**. Any row in your CSV that omits optional metadata columns automatically inherits these fallback values.

2. **Upload or Paste CSV Data:**
   * Drag and drop a `.csv` file onto the upload zone, tap to browse on mobile/desktop, or expand **Or Paste Raw CSV Text Directly** to paste tabular rows.

3. **Optional Batch GPS Backfill:**
   * Existing `Latitude` and `Longitude` values in your CSV are preserved untouched. To populate missing coordinates on site, tap **Fetch Device GPS** in the **Batch Device GPS Utility** and check **Fill blank GPS rows with current device GPS**.

4. **Filter & Export:**
   * Review summary KPIs (**Total Stations**, **Compliant Stations**, **Exceedance Count**, **Mean L<sub>Aeq</sub>**).
   * The table lists L<sub>A05</sub>, L<sub>A10</sub>, L<sub>A50</sub>, L<sub>A90</sub> and L<sub>A95</sub> for every station.
   * Filter the table by **All**, **Exceedances Only**, or **Compliant Only**, then click **Download Calculated CSV** to export the complete dataset.
   * Tick **Energy-Mean Summary** to add the summary row (same rules as Mode 1, including duration weighting) for the stations currently shown, and to switch the KPI card from arithmetic to energy-mean L<sub>Aeq</sub>. The downloaded CSV then ends with a `SUMMARY (n=…)` row covering all valid stations.

## 6. CSV Input & Output Schema Reference

### 6.1 Accepted Input Columns

Only `LAeq`, `LAmax`, and `LAmin` are strictly required. Column headers are matched case-insensitively, and any unrecognized extra columns (such as `Observer` or `Weather`) are preserved automatically in the exported CSV.

| Column Header | Accepted Aliases | Required | Description & Accepted Values |
| :--- | :--- | :---: | :--- |
| `Station` | `Station_ID`, `Name`, `LocationName`, `ID`, `Site`, `Point` | Optional | Station identifier; auto-numbered (`STN-01`, `STN-02`...) if blank. |
| `Latitude` | `Lat`, `Y` | Optional | Decimal degrees (&minus;90 to +90). Values outside this range are left blank. |
| `Longitude` | `Lon`, `Long`, `Lng`, `X` | Optional | Decimal degrees (&minus;180 to +180). Values outside this range are left blank. `Northing` / `Easting` (UTM) columns are passed through unchanged as extra columns. |
| `LAeq` | `Leq`, `LAeq_dBA`, `Leq_dBA` | **Yes** | Equivalent continuous A-weighted sound level in dB(A). |
| `LAmax` | `Lmax`, `LAmax_dBA`, `Lmax_dBA` | **Yes** | Maximum A-weighted sound level in dB(A) (L<sub>Amax</sub> &ge; L<sub>Aeq</sub>). |
| `LAmin` | `Lmin`, `LAmin_dBA`, `Lmin_dBA` | **Yes** | Minimum A-weighted sound level in dB(A) (L<sub>Amin</sub> &le; L<sub>Aeq</sub>). |
| `Duration_min` | `Duration`, `Period_min`, `Minutes`, `Dur`, `T` | Optional | Averaged period in minutes (e.g., `3`, `5`, `10`, `15`). |
| `Weighting` | `Time_Weighting`, `Response`, `Wt` | Optional | `Slow` (1.0 s) or `Fast` (0.125 s). |
| `Framework` | `Standard`, `Guideline`, `Regulation` | Optional | `NESREA`, `FMENV`, `WHO`, or `Custom`. |
| `Environment` | `Zone`, `Location`, `LandUse`, `Receptor` | Optional | Zone code or keyword (e.g., `Residential`, `Hospital`, `Commercial`, `Industrial`). |
| `Period` | `TimePeriod`, `DayNight`, `Shift` | Optional | `Day` (`Daytime`) or `Night` (`Nighttime`). |
| `Limit_dBA` | `Limit`, `Threshold`, `RegulatoryLimit` | Optional | Explicit numeric limit in dB(A) overriding keyword rules for that row (the zone is then tagged *CSV limit override* in the results). |
| `Method` | `Ln_Method`, `EstimationMethod`, `Model` | Optional | L<sub>n</sub> method for that row: `Field`, `Lmax-ratio` (or `Ratio`), or `Gaussian` (or `Tippett`). Blank uses the batch default. |

### 6.2 Sample Multi-Environment CSV Input

```csv
Station,Latitude,Longitude,Framework,Environment,Period,LAeq,LAmax,LAmin,Duration_min,Weighting,Limit_dBA
STN-01,4.815600,7.049800,NESREA,Zone A: Hospital & School Gate,Day,44.2,49.8,39.5,5,Slow,
STN-02,4.821400,7.053200,NESREA,Zone B: Residential Estate,Day,48.6,54.2,43.1,5,Slow,
STN-03,,,NESREA,Zone B: Residential Estate,Night,43.8,49.5,38.9,10,Slow,
STN-04,4.830150,7.061900,NESREA,Zone E: Industrial Perimeter,Day,68.4,75.1,62.0,15,Fast,
STN-05,4.834900,7.068400,FMENV,Compressor House Work Area,Day,87.6,93.4,82.1,10,Fast,
STN-06,4.809200,7.041100,Custom,Compressor Skid Boundary,Day,64.0,72.5,57.8,15,Slow,65
```

### 6.3 Exported CSV Columns

Both **Export Session CSV** (Mode 1) and **Download Calculated CSV** (Mode 2) output standardized columns:
`Station_ID`, `Latitude`, `Longitude`, `GPS_Accuracy_m`, *[any passthrough columns]*, `Regulatory_Standard`, `Environment_Zone`, `Assessment_Period`, `Limit_dBA`, `LAeq_dBA`, `Delta_dBA`, `Compliance_Flag`, `LAmax_dBA`, `LAmin_dBA`, `Duration_min`, `Weighting`, `Ln_Method`, `Sample_Count_N`, `d2_Factor`, `Sigma_dBA`, `LA05_dBA`, `LA10_dBA`, `LA50_dBA`, `LA90_dBA`, `LA95_dBA`, `Skew_Diagnostic`, and `Timestamp`.

## 7. Data Persistence & Privacy

* **Local Storage Keys:** Settings are saved automatically under `acoustic_ln_settings_v2` and logged stations under `acoustic_ln_session_log_v2`.

* **100% Client-Side Execution:** No acoustic measurements, GPS coordinates, or CSV files are ever transmitted to an external server.

* **Backup Best Practice:** Clearing browser cache/site data or using Private/Incognito mode removes `localStorage` entries. Always click **Export Session CSV** at the end of a field shift to archive your survey records.

## 8. Regulatory Reporting Disclaimer

Estimated L<sub>A05</sub>, L<sub>A10</sub>, L<sub>A50</sub>, L<sub>A90</sub>, and L<sub>A95</sub> values computed by this tool are screening estimates (field-calibrated, report-convention or theoretical Gaussian, depending on the method selected) derived from summary descriptors (L<sub>Aeq</sub>, L<sub>Amax</sub>, L<sub>Amin</sub>). Regulatory limits are generally defined over the full day or night period, so comparing a short-sample L<sub>Aeq</sub> (for example 5 or 15 minutes) with them is a screening indication, not a formal compliance determination. Always confirm limit values against the current gazetted text before reporting. In formal regulatory baseline or compliance submissions (such as ISO 1996-2, NESREA, or FMEnv EIA reports), back-calculated percentiles must be clearly labeled as **Estimated (Screening)** and should not substitute for directly logged SLM percentile distributions whenever L<sub>n</sub> logging is available.
## 9. License & Contributions

This project is open source. See the `LICENSE` file in the repository. Issues and pull requests (corrections to regulatory values with a cited source are especially welcome) can be raised on the GitHub repository.
