# Java Automation Testing Dataset

Dataset for fine-tuning LLMs on Java automation testing (Selenium, TestNG, JUnit).

## Format

JSONL format - each line is a valid JSON with:
- `instruction` - the task/request
- `output` - the Java code solution

## Examples

- Page Object Model patterns
- Selenium WebDriver tests
- TestNG/JUnit annotations
- Explicit waits
- Data Providers
- API testing with RestAssured
- Drag & Drop, Alerts, iFrames
- Browser Stack / Remote WebDriver
- Soft Assertions
- Table testing
- Listeners

## Usage

For fine-tuning with LLaMA-Factory:

```bash
# Convert to training format
llamafactory-cli data preprocess \
  --dataset java_auto_test \
  --template llama3 \
  --output_path /path/to/output
```

## Stats

- Total examples: 20
- Focus: Java + Selenium + TestNG

## License

MIT
