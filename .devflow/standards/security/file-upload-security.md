# File Upload Security Standard

When file uploads exist:
- validate size
- validate allowed types
- do not trust client MIME type alone
- generate safe storage names
- prevent executable upload where applicable
- store outside public execution paths when appropriate
- scan files when risk requires
- enforce authorization
- protect downloads
- prevent path traversal
- log security-relevant events without sensitive content
