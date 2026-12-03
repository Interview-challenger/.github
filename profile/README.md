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

[![The platform architecture](https://raw.githubusercontent.com/Interview-challenger/.github/main/profile/assets/architecture.png)](https://www.interviewchallenger.com)

One offer goes in, a private preparation site comes out. The API queues the job
instead of holding the request open, a Celery worker runs the generation engine,
and the result is published to Cloudflare Pages under a password. The database,
the queue and the cache stay on the private network; only the published site is
reachable.

Closed beta, twenty seats: https://www.interviewchallenger.com

The source is private while the beta runs. Write to hello@interviewchallenger.com.
