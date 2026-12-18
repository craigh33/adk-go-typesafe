# Direct System One evaluation

Set your TypeSafe API key and API base URL, then run from the repository root:

```bash
export TYPESAFE_API_KEY='...'
export TYPESAFE_BASE_URL='https://api.typesafe.ai'
export TYPESAFE_MODEL='jev-1.16.0'
go run ./examples/typesafe-evaluate "I was charged twice. Please refund the duplicate payment."
```

`TYPESAFE_BASE_URL` is optional and defaults to `https://api.typesafe.ai`. Use the API root, without `/v1/systemone`. Omit `TYPESAFE_MODEL` to use `jev-latest`.

Sends structured state with Choice, Score, and Noul questions in one request. Prints answers, probabilities, confidence, model identity, and token usage. A live call uses your TypeSafe account.
