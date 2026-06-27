## CS320 Project
## Module Eight Journal Reflection

**How can I ensure that my code, program, or software is functional and secure?**

For me it comes down to testing early and testing often. Writing unit tests with JUnit for the Contact, Task, and Appointment services helped me catch edge cases I wouldn't have thought of just from reading the code, like invalid lengths or null inputs. I also tried to validate input data right at the point it enters the system (in the constructors and setters) instead of trusting it'll be checked somewhere else later. Security-wise, that means rejecting bad data immediately rather than letting it slip through and cause problems down the line.

**How do I interpret user needs and incorporate them into a program?**

I start with the requirements doc and break it down into specific, testable rules; things like "contact ID can't exceed 10 characters" become actual validation logic and a matching test case. If a requirement is vague, I try to think about how the client would actually use the feature day to day, then design around that instead of just the literal wording. Writing the tests first, or right alongside the code, helped me make sure I was actually building what was asked for and not just what was easiest to code.

**How do I approach designing software?**

I try to keep things simple and modular. Each service (Contact, Task, Appointment) handles its own data and logic, which made it a lot easier to test and debug independently. I think about constraints up front (field lengths, required vs optional fields) before writing methods, since that shapes the whole class. I also lean on consistent patterns across classes, like throwing IllegalArgumentException for bad input, so the codebase stays predictable.
