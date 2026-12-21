# When a JSON repair earns the wrong reward

A model fixes the timeout but changes `"enabled": true` to `"enabled": 1`. Python will call those dictionaries equal. A grader using that comparison rewards a repair that changed the type of an unrelated setting.

[Huduga’s post](https://x.com/zaph0id/status/2134565631378727331) pointed to [Bharat’s JSON repair exercise](https://bsbarkur.github.io/explainers/rl-on-apple-silicon/json-config-repair-episode/). It separates feedback during editing from grading the final submission. I built a small independent fixture to test that last check.

## Try the 47 cases

The target is `{"timeout": 30, "retries": 3, "enabled": true}`. Key order is free. This fixture requires all three fields, the exact types and values, no extra fields and no repeated names.

| Grader | Valid repairs rejected out of 6 | Invalid repairs rewarded out of 41 |
| --- | ---: | ---: |
| Exact text | 5 | 0 |
| Python parsed dictionary equality | 0 | 8 |
| Reject duplicates, check keys, types and values | 0 | 0 |

[Download the inputs and verdicts](repair.csv). Each row includes the raw JSON. Keep it intact until grading, since loading it into a dictionary can erase a repeated name.

## Where the eight came from

Six inputs put the integer 1 in the Boolean field, one for each key order. Two more repeated the retries field and ended with 3. The default Python decoder kept that last value. Reversing the conflicting pair changed the verdict.

To reproduce, permute the target and four mutations independently. Replace the flag with 1, add a debug field, set timeout to 31, or remove the flag. Add three repeated retries pairs in order (0, 3), (3, 0) and (3, 3). For the strict check, reject duplicate names while reading pairs, then compare the key set and require each value to match both the type and value of its reference.

This tests a flat configuration under explicit rules. It does not measure model quality or evaluate the course’s own grader. The counts depend on the chosen permutations.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
