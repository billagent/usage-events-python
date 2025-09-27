# Usage Events Python Client

This is the Python client for the BillAgent Usage Events API.

## Installation

```bash
pip install billagent-usage-events
```

## Usage

```python
from billagent_usage_events import UsageEventsApi, Configuration

# Configure the API client
config = Configuration(
    host='https://api.billagent.ai',
    api_key='your-api-key-here'
)

# Create the API instance
api = UsageEventsApi(config)

# Process a usage event
usage_event = {
    'sku_id': 'your-sku-id',
    'contract_uuid': 'your-contract-uuid',
    'event_time': '2024-01-01T00:00:00Z'
}

response = api.intake_usage_event(usage_event)
print(response.term_matches)
```

## API Reference

### UsageEventsApi

#### `intake_usage_event(body: V1IntakeUsageEventRequest)`

Processes a usage event and returns matched terms.

**Parameters:**
- `body`: The usage event data

**Returns:**
- `V1IntakeUsageEventResponse`: Response containing term matches and errors

## Authentication

This client uses API key authentication. Get your API key from the BillAgent dashboard.

## License

Copyright 2025 BillAgent.ai Inc.
