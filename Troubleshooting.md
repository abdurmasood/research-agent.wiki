# Troubleshooting

## API Key Errors

Ensure your `.env` file has valid API keys:

```bash
# Check if .env exists
cat .env

# Verify keys are set
echo $ANTHROPIC_API_KEY
```

## Import Errors

Make sure virtual environment is activated:

```bash
source venv/bin/activate
pip install -r requirements.txt
```

## [Parallel.ai](https://parallel.ai/) Issues

If you don't have access to [Parallel.ai](https://parallel.ai/) yet:

1. Contact `support@parallel.ai` to request API access
2. See documentation at https://docs.parallel.ai
