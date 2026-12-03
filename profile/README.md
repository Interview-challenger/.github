# Interview Challenger

Preparation for one specific job interview, built from the offer itself.

[![The generated prep site](https://raw.githubusercontent.com/Interview-challenger/.github/main/profile/assets/site-index.jpg)](https://www.interviewchallenger.com)

Paste the link to a job offer and you get a private site about that company and
that role: the pages worth reading, and graded quizzes that tell you where you
actually stand. Password-protected, editable in place, in up to three languages.

[![A graded quiz with the answer key](https://raw.githubusercontent.com/Interview-challenger/.github/main/profile/assets/site-qcm.jpg)](https://www.interviewchallenger.com)

- **Not a question bank.** Everything is derived from the offer and the company's
  public pages.
- **Not a live copilot.** It prepares you before the interview; it does not
  assist during it.

## How it works

<a href="https://www.interviewchallenger.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Interview-challenger/.github/main/profile/assets/architecture-dark.svg" />
    <img
      alt="Architecture: a visitor reaches the landing page and the console, the FastAPI API queues the work, the Celery worker runs the generator, and the result is published as a private site."
      src="https://raw.githubusercontent.com/Interview-challenger/.github/main/profile/assets/architecture-light.svg"
      width="1260"
    />
  </picture>
</a>

One offer goes in, a private preparation site comes out. The API queues the job
instead of holding the request open, a Celery worker runs the generation engine,
and the result is published to Cloudflare Pages under a password. The database,
the queue and the cache stay on the private network; only the published site is
reachable.

Closed beta, twenty seats: https://www.interviewchallenger.com

The source is private while the beta runs. Write to hello@interviewchallenger.com.
