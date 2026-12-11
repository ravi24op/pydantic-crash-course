# Pydantic Crash Course

Six standalone Python examples for learning how Pydantic validates, transforms, and serializes structured data. They use sample patient records; no service or real patient data is needed.

1. [Model and field basics](1_pydantic_why.py)
2. [Field validators](2_field_validator.py)
3. [Model validators](3_model_validator.py)
4. [Computed fields](4_computed_fields.py)
5. [Nested models](5_nested_models.py)
6. [Serialization](6_serialization.py)

## Run locally

Use Python 3.10 or later and Pydantic v2.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install 'pydantic[email]>=2,<3'
python 1_pydantic_why.py
```

Run each file on its own, then change the sample values to see what Pydantic accepts or rejects.
