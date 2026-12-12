+++
date = '2026-12-12T18:32:15+09:00'
title = 'Amazon Bedrock and Open WebUI'
+++

> I'm _very_ late to the world of static site generator blogs, and this
> is my attempt to keep up with the times. I've had a WordPress blog for
> years, but I hardly update it. This blog is an excuse to learn how
> static site generators work and a place to write about software
> engineering (and maybe other things).

A family member used LLMs for work but had data privacy concerns.[^company]
I decided to host a private LLM, thinking that it would be good to get
some DevOps practice and experience in self-hosting services for AI.

[^company]: There was the option of asking the company for an enterprise
AI plan, but I liked a challenge.

The most secure option would have been to splash out on a Mac
mini and put Qwen or DeepSeek on it, but I'm at a stage where I really
don't want to maintain hardware infrastructure.

## Not so private

[Amazon Bedrock](https://aws.amazon.com/bedrock/) was the next best
option: it hosts frontier models and ostensibly has zero data retention.
This contrasted with, say, OpenRouter, which, as it says on the tin,
routes requests to other AI providers. I didn't want to spend time
figuring out each provider's privacy terms. Then I read the
documentation.

- There are two endpoints: `bedrock-runtime` and `bedrock-mantle`; the
  latter seems to be a legacy endpoint.
- For authentication, I could use access/secret keys or generate an API
  key; the latter was discouraged.
- There's an entire section called [Model availability & compatibility](https://docs.aws.amazon.com/bedrock/latest/userguide/models.html),
  which you (or your agent) have to dig through to find out if what you
  want is possible. A model may support only `bedrock-runtime`, lack
  support for the OpenAI interfaces, and be unavailable in your region of
  choice. And even if you find a `bedrock-mantle` model, your region may
  not support `bedrock-mantle`!

## Making it pretty

I was searching for a web interface that I could host quickly using
Docker, and settled on [Open WebUI](https://openwebui.com/). A friend
has recently recommended [Unsloth](https://unsloth.ai/), which I'll
check out next time.

Open WebUI could connect to Bedrock ([docs](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-openai-compatible/)),
but with limitations. It had native `bedrock-mantle` integration, but
not `bedrock-runtime`, which limited me to a subset of models. The docs
suggested using [Bedrock Access Gateway](https://github.com/aws-samples/bedrock-access-gateway)
or stdapi.ai, but those have been deprecated. It also suggested LiteLLM,
but I wanted something more lightweight.

## Frontier models, you say?

I discovered these constraints the hard way. I set up an
EC2 instance on AWS running [NixOS](https://nixos.org/) (new to me),
installed Docker, and got Gemini to cobble together a Docker Compose
file that ran Open WebUI and Caddy. Once I had Open WebUI hosted and
running, I created a Bedrock API key and was excited to try Anthropic's
models.

But I couldn't access them. I don't remember the actual error messages,
but they were the same for OpenAI's models. I eventually figured out that
it was faster to try chatting to these models in the AWS Bedrock
playground to see which models I had access to, and I realised that I
only had access to a subset (mainly the Chinese ones). To access the
frontier models, I had to "contact sales". Great.

## Solving the puzzle

This was a giant [constraint satisfaction problem](https://en.wikipedia.org/wiki/Constraint_satisfaction_problem).
I had to:

1. use `bedrock-mantle`, because Open WebUI required it;
2. choose a region that supported it; and
3. find a model that supported both `bedrock-mantle` and in-region
   inference in that region.

After a lot of trial and error and back-and-forth reading of the
documentation, I settled on using `deepseek.v3.2`: yes, the model from a
year ago. It supported `bedrock-mantle`, in-region inference from
`ap-southeast-2` (Sydney)[^sydney], and was good back in its day.

[^sydney]: `ap-southeast-1` (Singapore), where my EC2 instance was, did
not support `bedrock-mantle`.

What I would have liked was a tool that took my constraints and
returned a list of models that I could use. In hindsight, I could have
fed the documentation to an LLM.

In Open WebUI, I created a connection to `https://bedrock-mantle.ap-southeast-2.api.aws/v1`
with Bearer authentication, and it worked! Anthropic's and OpenAI's
models also showed up in the Open WebUI list, but as mentioned earlier,
they didn't work. They weren't even supported by `bedrock-mantle`, which
made me wonder why they even appeared.

The feedback from the user: _"Dumber than Gemini"_.

## Zero data retention

Bedrock has extensive [documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)
about data retention, but I'll summarise the key commands for
`bedrock-mantle`:

```bash
export BEDROCK_API_KEY=<bedrock_api_key>
curl -X PUT https://bedrock-mantle.ap-southeast-2.api.aws/v1/data_retention \
  -H "x-api-key: $BEDROCK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "none" }'
curl https://bedrock-mantle.ap-southeast-2.api.aws/v1/data_retention \
  -H "x-api-key: $BEDROCK_API_KEY"
```

## Amazon Ergo

Then on 1 Dec 2026, approximately two weeks after I started this
adventure, Amazon launched [Ergo](https://aws.amazon.com/products/ergo/),
a frontier open-weight model.

It didn't support `bedrock-mantle`. But since it was open-weight, I
thought there was a good chance that I didn't have to "contact sales"
for access. I asked Gemini (my go-to LLM with up-to-date knowledge) for
Bedrock proxies (totally forgetting that there was LiteLLM, as mentioned
above), and found [Bifrost](https://www.getmaxim.ai/bifrost). Gemini
modified my Docker Compose file and I got it running and configured
quickly. The API key didn't work for some reason, so I used the usual
AWS access/secret key instead. And it worked: I was interacting with
Ergo through Open WebUI!

The feedback from the user: _"A lot smarter now"_.

## It was nice knowing you, Bifrost

I had planned to vibe-code a lightweight alternative to Bifrost this
weekend: its job would be to convert the `bedrock-runtime` API into
an OpenAI-compatible (hence Open WebUI-friendly) one: same as Bifrost
but without all the bells and whistles.

However, when I revisited the Bedrock documentation, I found out
that Ergo supported the Chat Completions and Responses APIs, which are
OpenAI-compatible!

I created a connection to `https://bedrock-runtime.ap-southeast-1.amazonaws.com/openai/v1`
(I don't think the region matters, because Ergo doesn't have in-region
inference). The connection test to get models failed, but that's because
_"The OpenAI-compatible GET /openai/v1/models operation and
client.models.list() aren't available on bedrock-runtime."_ ([docs](https://docs.aws.amazon.com/bedrock/latest/userguide/models-get-info.html))
But when I specified a model ID (`global.amazon.ergo-1.0` in this case)
to invoke, it worked.

In the spirit of minimalism, I've stopped using Bifrost. I may have to
revive it if in the future I want to use a `bedrock-runtime` model
without the Chat Completions or Responses API (and if I don't have to
"contact sales" for access).

## Zero data retention, redux

There's still an issue: I've moved from `bedrock-mantle` to
`bedrock-runtime`, which means that the commands I listed above for
data retention do not apply anymore. Furthermore, I'm using global
inference for Ergo, so it's unclear how regional settings apply.

At the time of writing, Bedrock has [projects](https://docs.aws.amazon.com/bedrock/latest/userguide/projects.html)
as a preview feature. I tried modifying the data retention mode of the
`default` project, but it wasn't allowed. I created a project and, to my
delight, I could set the data retention policy through the UI. There's
also a command-line option:

```bash
aws bedrock update-project \
    --project-identifier proj_abcdefghijklmnopqrst \
    --data-retention mode=none
```

Associating API calls with a project requires extra headers, which
Open WebUI fortunately supports. Apparently
`OpenAI-Project: <project_id>` is sufficient. I'd like to confirm that
it works, but in the project dashboard it says _"These charts show all
runtime usage in this account. Usage for a single project is not
available yet."_ But I suspect this is just a UI limitation and I could
check usage in CloudWatch.

It is also possible to set data retention at the account level on the
Settings page. However, I'm still not sure how global inference interacts
with data retention set at either project or account level.

## Was it worth it?

Yes. I could have spent five minutes signing up for Claude Pro and
[entrusted Anthropic with my family member's data](https://www.bbc.com/news/articles/cly5qgjk5ywo).
Instead, I spent hours wrangling with bad documentation (even from AWS)
and integration, which I knew from experience was going to be tricky.
But I learnt a lot, and more importantly, my family member is happy.

I wouldn't be surprised if, over the next few months, an endpoint is
deprecated, a tool stops being supported, or a Really Good Frontier Model
appears whose benefits outweigh the pain of integrating it. Or I may
follow the path of those who build their own rigs and run the latest
DeepSeek or Qwen instead. Such is the price of privacy.

## Postscript

I dogfooded my setup and fed an initial draft of this post to Ergo for
copyediting. It suggested useful stylistic suggestions and fixes
for awkward sentences, and the post went through three drafts. I'll
never outsource writing to AI, but it makes a useful editor.
