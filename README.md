# DataManagementProj



Data Sources:
https://docs.github.com/en/rest/search/search?apiVersion=2026-03-10#search-issues-and-pull-requests
https://github.com/scipy/scipy/labels?page=3
https://www.kaggle.com/datasets/coderanand/university-query-priority-classification

Github api documentation: https://docs.github.com/en/rest/search/search?apiVersion=2026-03-10#search-issues-and-pull-requests

Query i used on https://data.stackexchange.com/stackoverflow/query/edit/1942912 is below:

SELECT TOP 2000
    'stackoverflow' AS source,
    Title AS raw_text,
    Score
FROM Posts
WHERE PostTypeId = 1
    AND Score IS NOT NULL
    AND Title IS NOT NULL
ORDER BY Score DESC

Kaggle: priority labels already exist (Low/Medium/High), direct passthrough, no inference needed.
GitHub scipy: no native priority field, so we start with the title prefix which is a community convention in scipy. BUG is always High. Ambiguous labels like MAINT, BLD, DEP, CI start at Medium, then we scan the description text for urgency keywords (error, crash, security, etc.) and bump up one level if found. DOC, TST, BENCH are Low. Anything unrecognized defaults to Medium.
Stack Overflow: no priority field, so we classify from the question text. Urgency keywords (error, crash, broken, etc.) map to High, help-seeking keywords (how to, difference between, etc.) map to Medium, and questions matching neither default to Low unless score is above 3000, then Medium since high-vote questions are still widely encountered problems.
