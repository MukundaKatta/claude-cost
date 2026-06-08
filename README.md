# claude-cost

[![Crates.io](https://img.shields.io/crates/v/claude-cost.svg)](https://crates.io/crates/claude-cost)
[![Documentation](https://docs.rs/claude-cost/badge.svg)](https://docs.rs/claude-cost)
[![CI](https://github.com/MukundaKatta/claude-cost/actions/workflows/ci.yml/badge.svg)](https://github.com/MukundaKatta/claude-cost/actions/workflows/ci.yml)
[![License](https://img.shields.io/crates/l/claude-cost.svg)](https://crates.io/crates/claude-cost)

**Compute the USD cost of a Claude API call from its `usage` block.**

Cache-aware (`cache_creation_input_tokens`, `cache_read_input_tokens`),
works for both the Anthropic first-party API and AWS Bedrock model IDs
(versioned `anthropic.claude-sonnet-4-5-v1:0`, inference profiles like
`us.anthropic.claude-haiku-4-5`, and full ARNs). Bring-your-own pricing
override. No SDK dependency.

## Why this exists

The first time I tried to estimate my own Anthropic spend in a Rust
service, three things went wrong:

1. **Cache reads are ~10% of input**, not free. A simple `tokens *
   per_mtok` formula understates cost by 10-40% when prompt caching is
   on, and overstates it when cache reads dominate.
2. **Bedrock changes the model name shape.** `claude-sonnet-4-5` works
   on Anthropic; on Bedrock it's `anthropic.claude-sonnet-4-5-v1:0`, or
   `us.anthropic.claude-sonnet-4-5` if you route through an inference
   profile, or an ARN if you copy-pasted from the console. All four
   need to land on the same price row.
3. **Pricing tables in random gists go stale within a quarter.** I
   wanted one place where I could pin a version and know the math.

So this crate is a thin, tested, no-dependency function that turns a
usage block into a dollar number, and a small lookup table that
normalizes every model-id shape Anthropic and Bedrock use.

## Install

```toml
[dependencies]
claude-cost = "0.1"

# Optional: deserialize Usage straight from Anthropic's JSON response
claude-cost = { version = "0.1", features = ["serde"] }
```

## Worked example

A Sonnet 4.5 call with prompt caching enabled:

```rust
use claude_cost::{default_pricing, Usage};

let pricing = default_pricing("claude-sonnet-4-5").unwrap();
let usage = Usage {
    input_tokens: 423,            // fresh prompt tokens
    output_tokens: 18,            // completion
    cache_creation_input_tokens: 0,
    cache_read_input_tokens: 380, // 380 tokens hit the cache
};

let cost = pricing.cost_for(&usage);
// 423 * 3.00 + 18 * 15.00 + 380 * 0.30
//   = 1269 + 270 + 114
//   = 1653 USD per 1M tokens
//   = 0.001653 USD per call
assert!((cost - 0.001653).abs() < 1e-9);
```

Same model, four different IDs, all resolve to the same row:

```rust
default_pricing("claude-sonnet-4-5").unwrap();
default_pricing("anthropic.claude-sonnet-4-5-v1:0").unwrap();
default_pricing("us.anthropic.claude-sonnet-4-5").unwrap();
default_pricing(
    "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-sonnet-4-5-v1:0",
).unwrap();
```

## Bring your own pricing

For a model that isn't in the bundled table, supply rates directly:

```rust
use claude_cost::{Pricing, Usage};

let custom = Pricing {
    input_per_mtok: 1.25,
    output_per_mtok: 5.0,
    cache_read_per_mtok: 0.125,
    cache_write_per_mtok: 1.5625,
};
let usage = Usage { input_tokens: 1_000_000, ..Usage::default() };
assert_eq!(custom.cost_for(&usage), 1.25);
```

## Built-in models (0.1.x)

| Model                       | Input | Output | Cache read | Cache write |
|-----------------------------|-------|--------|------------|-------------|
| claude-opus-4-8             | 5.00  | 25.00  | 0.50       | 6.25        |
| claude-opus-4-7             | 5.00  | 25.00  | 0.50       | 6.25        |
| claude-opus-4-6             | 5.00  | 25.00  | 0.50       | 6.25        |
| claude-sonnet-4-6           | 3.00  | 15.00  | 0.30       | 3.75        |
| claude-sonnet-4-5           | 3.00  | 15.00  | 0.30       | 3.75        |
| claude-haiku-4-5            | 1.00  | 5.00   | 0.10       | 1.25        |
| claude-3-5-sonnet-20241022  | 3.00  | 15.00  | 0.30       | 3.75        |
| claude-3-5-haiku-20241022   | 0.80  | 4.00   | 0.08       | 1.00        |

All USD per 1M tokens. Source: anthropic.com/pricing and
aws.amazon.com/bedrock/pricing as of 2026-Q2. **Verify before billing.**

## What it does NOT do

- **No HTTP client.** This crate does not talk to Anthropic or Bedrock.
  Pass it the `usage` block your SDK already returned.
- **No usage tracking.** If you want a ledger (group by request id,
  daily aggregates, etc.), wrap it yourself or see the sibling crate
  [`agenttrace-rs`](https://crates.io/crates/agenttrace-rs).
- **No tokenizer.** Token counts come from the API response, not from
  re-tokenizing your prompt.
- **No prompt-caching logic.** Just the cost math given the usage
  numbers the API returns.

## Related

- Python equivalent: [`bedrock-kit`](https://github.com/MukundaKatta/bedrock-kit)
  embeds the same logic inside a fuller Bedrock client.
- Cache hit-ratio observability:
  [`cachebench`](https://github.com/MukundaKatta/cachebench) (Python).
- Run-level cost+latency aggregation:
  [`agenttrace-rs`](https://crates.io/crates/agenttrace-rs).

## License

Dual-licensed under MIT or Apache-2.0.
