This page introduces the database design.

Role Collection
---------------
| name        | type   | default | max length | min length | required | unique | regex | description             |
|-------------|--------|---------|------------|------------|----------|--------|-------|-------------------------|
| name        | string |         | 80         |            |          | true   |       | name of the role        |
| description | string |         | 255        |            |          |        |       | description of the role |

User Collection
---------------
