# Welcome to the tdd-payroll-fastapi wiki!

From Wave, "This challenge will help us understand your core strengths as well as your thought process and allow us to streamline the interview accordingly. We are looking to see what you would consider production level code, so please reflect the practices that you believe are important to serve this purpose. Specifically, we are looking for simple, structured code with a clear separation of concerns."

## Design Decisions/Assumptions

After my initial chat with Helenja and as [found online](https://www.beforeyouapply.com/team/engineering-at-wave), Wave primarily uses the Django REST framework for APIs/backend. While I wanted to go with that option, in light of the fact that Wave encourages exploration and experimentation with brand new technologies, I decided to use Python (3.9.6) and leverage FastAPI (0.66.0) to demonstrate my ability to quickly pick up a new framework, and simultaneously brush up on the Python dev ecosystem as I've been a little out of touch due to primarily working with TS/JS codebases for my previous job 😅


FastAPI claims to be a high performance framework (on par with Node/Go) to rapidly develop production-ready code taking direct inspiration from Django with out of the box niceties like automatic OpenAPI 2.0 docs and [more](https://fastapi.tiangolo.com/features/#features). Also, based on the data and problem statement, I took some time to look [into the performance claims](https://github.com/tiangolo/fastapi/issues/1664#issuecomment-653580642), and given my design relies on DB and i/o operations which this framework shines in, I've committed to using it for this challenge.

Next, I looked at the data provided, and given there were some tight assumptions, I opted away from testing consistency of the data or worrying too much about the logic parts as they felt straightforward. Instead, I decided to demonstrate my ability to think for production, scale and actually put myself in the shoes of a potential Senior Dev @ Wave, tasked to prototype this system from the early days.

> P.S. If I wasn't curious about/wanted to brush up on Django specifically, I'd have opted for an autoscaling serverless build directly on AWS with S3, RDS (PgSQL) for store, along with lambda functions to trigger events and API gateway + IAM roles to set uploads via pre-signed urls. At an early stage, time-to-market matters a lot, and this would make things a lot faster!

Nonetheless, since we assume early stages for Wave, employee count would be the key factor in determining the number of rows in the CSV. In the sample, we have data from Feb, Nov, and Dec 2023 (unordered) for the 4 employees who have been working. Over the course of 3 months, it seems that employees are not working every single day:

| employee id | days_worked |
|-------------|-------------|
| 1           | 6           |
| 2           | 8           |
| 3           | 8           |
| 4           | 9           |

Therefore, we can extrapolate and make a safe assumption for [302 employees](https://en.wikipedia.org/wiki/Wave_Financial), with each working an avg. of 7.75 days over a 3 month span generating a CSV of roughly 2341 rows. If we are to consider for an annual time-report sheet, that number becomes ~9364. Rounding up to 10k rows, our CSV size would be roughly 400kb which is still extremely manageable given current technology. 

However, imagine a few years down the line - Wave reaches a scale similar to Amazon (1,298,000 employees) - this would net us a sizeable 10,059,500 row CSV and that just still with only 3 months worth of data! As you can see [here](http://eforexcel.com/wp/downloads-18-sample-csv-files-data-sets-for-testing-sales/) 5 million records, zipped, is roughly 200 MB.

### Solving for Scale 

Dask to the rescue IMAGE

Dask helps us solve numerous things in one go. Most notably, we can bulk process multiple CSVs in parallel even in tight memory constraints. This reduces the acts of globbing for multiple, size-varying time-reports, chunking, concatenating, processing etc. to a one line function without us manually doing any of these things separately. Therefore, I'm leveraging this to read the CSV file into memory to perform logical operations in order to generate the JSON response.

### Setup Instructions

### Testing

### Production Considerations

- If the scope is limited to instructions, then this doesn't apply as we don't care about user authentication/authoriaztion - but, for extending auth capabilities, we'd create a separate `django-admin startapp users` app to create a panel for public use which is custom tailored and not dependant on the private django-admin panel where the admin account resides


### Compromises


2. Answers to the following questions:
   - How did you test that your implementation was correct?
   - If this application was destined for a production environment, what would you add or change?
   - What compromises did you have to make as a result of the time constraints of this challenge?


### Resources referred to

#### Python

- https://github.com/pyenv/pyenv/blob/master/COMMANDS.md
- https://medium.com/analytics-vidhya/optimized-ways-to-read-large-csvs-in-python-ab2b36a7914e
- https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Deployment
- https://florimond.dev/en/posts/2019/08/introduction-to-asgi-async-python-web/

#### Miscellaneous

- https://techblog.fexcofts.com/2019/07/28/programming-for-performance-go-and-scala-akka/
- https://httpstatuses.com/
