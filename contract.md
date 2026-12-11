# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

One return, sent as `dataframe_split` with these twelve fields as its columns, in this order. Every field is a number (double), and all twelve are required: leaving any one out is a bad request.

1. `filing_status` (required)
2. `wages_amt` (required)
3. `taxable_interest_amt` (required)
4. `other_income_amt` (required)
5. `total_income` (required)
6. `agi_amt` (required)
7. `deduction_amt` (required)
8. `deduction_missing` (required)
9. `total_tax_amt` (required)
10. `withholding_amt` (required)
11. `tax_to_agi` (required)
12. `deduction_to_agi` (required)

The call also sends an `Authorization` header with the bearer token read from the secret `course-week-05` (key `endpoint-token`), and waits at most `TIMEOUT_SECONDS` (30 seconds).

## Back on success

Status code 200. The score is the first value of the `predictions` list in the JSON response (`predictions[0]`): `yes` or `no`, a relative risk indicator. `get_score` returns that value.

## Back on failure

`get_score` returns `no score now` in each of these cases, and never a made-up score:

- Refused (status 401 or 403): the token is wrong or missing.
- Bad request (status 400, or another 4xx): for example, a required field is left out.
- No answer in time (no status code): the endpoint does not answer within `TIMEOUT_SECONDS`, so the call raises a timeout.
