We use an abbreviated agile methodology.

## Release planning

At the middle of each sprint we groom the backlog. Risks and dependencies are evaluated, context provided, and stories are added/removed from the backlog based on learning from the previous sprint.

Participants: PO/PM, Design Lead, and Engineering Lead

## Analysis/experience

The UX team elaborates backlog stories that have been flagged for move from "backlog" to "to do." 

Elaboration includes:

* A two-sentence narrative.
* Context
* In/out of scope
* Acceptance criteria
* Latest mocks

Participants: PO/PM, Design Lead

## Story Review / sprint planning

At the start of each sprint, we review the stories groomed for implementation. We aim to take on work that can be completed within one sprint. If a story seems like it'll need to span more than one sprint, that may be a sign that it needs to be broken into a smaller chunk of work. 

## Dev / research
 
Dev does dev magic, design/research do design/research magic.

Participants: Whole team

### Review

Pull requests are reviewed on a per-ticket basis for merge into `test`. Better to push to test more rather than less; we assume `test` will break. 

Stories are reviewed against acceptance criteria (AC) with test coverage. 

Once stories are reviewed, stories are pushed to `staging`. 

One reviewer required for any pull request (both `test` and `staging`). 

Anyone can review; ad-hoc. Prefer velocity. Signal to the team in slack if you've waited more than two hours for a review.

## Stakeholder communication

We bring users and stakeholders along in our process in multiple ways:

1. We engage the public directly, and document the results of that work through mocks and research summaries. Mocks end up in our repositories as sprint artifacts.
2. We hold regular meetings with stakeholders/partners, providing touchpoints for updates and steering.
3. We use multiple mailing lists for engaging around specific topics (e.g. `comms`, `steering`).
4. Our repositories are `public`, meaning that our stakeholders can subscribe to see *almost everything* we are doing on the product.
5. Federal stakeholders can join in our bi-weekly sprint reviews. These are not conversation spaces, but working spaces; however, they can see the work of the sprint, and see "how the sausage is made." 

The best way for people to reach our team is through the email address `fac@gsa.gov`. This is a group inbox, and multiple people are capable of addressing need. It is expected that the PMO lead/Comms lead will take joint responsibility for monitoring this communications channel.