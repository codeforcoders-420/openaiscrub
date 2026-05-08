# OpenAI Excel Scrubber - Spring Boot Project

This project lets you upload an Excel file, enter scrub rules in plain English, and download a cleaned Excel output file.

## What it does

1. Reads the first sheet from the uploaded Excel file.
2. Reads the first row as column headers.
3. Sends your scrub-rule text and headers to OpenAI.
4. OpenAI converts the rules into JSON.
5. Java validates and applies the rules using Apache POI.
6. Creates an output Excel workbook with:
   - `CleanData`
   - `RejectedRows`
   - `ScrubSummary`

## Tech Stack

- Java 17
- Spring Boot 3.3.5
- Apache POI
- Thymeleaf
- OpenAI Responses API

## Setup

### Option 1 - Replace API key directly

Open:

```text
src/main/resources/application.properties
```

Replace:

```text
openai.api.key=${OPENAI_API_KEY:PASTE_YOUR_OPENAI_API_KEY_HERE}
```

With:

```text
openai.api.key=sk-your-key-here
```

### Option 2 - Safer Windows environment variable

Open PowerShell:

```powershell
setx OPENAI_API_KEY "sk-your-key-here"
```

Close and reopen your terminal/IDE.

## Run the app

```bash
mvn spring-boot:run
```

Open browser:

```text
http://localhost:8080
```

## Sample scrub rule

```text
Remove rows where Rate is NA or $0.
If Rate is M, replace Rate with 0.0100.
Trim Modifier and remove special characters from Modifier.
Keep only Code, Modifier, Age Range, Rate, Effective Date.
```

## Supported Rule Actions

The app supports these actions:

- `exclude_row`
- `replace_value`
- `trim`
- `remove_special_characters`
- `format_decimal`

## Supported Conditions

- `equals`
- `not_equals`
- `contains`
- `blank`
- `not_blank`

## Important Notes

- Do not send the full Excel file to OpenAI. This app only sends headers and rule text.
- Excel processing happens locally in Java.
- If no API key is configured, the app has fallback logic for the sample Rate/Modifier scrub rules so you can still test it.
