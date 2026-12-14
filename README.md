# Mobile Hub Approval

A Flutter demo of a unified approval inbox: requests from HR, Finance and Procurement in one mobile app, where an approver can review each one and approve or reject it.

This is a personal demo built to show how I structure an approval workflow. It is not code from any employer, and all names and data in it are made up.

<p>
  <img src="docs/screenshots/dashboard.png" width="19%" alt="Dashboard with pending, approved and rejected counts">
  <img src="docs/screenshots/list.png" width="19%" alt="Pending requests with search and source badges">
  <img src="docs/screenshots/detail.png" width="19%" alt="Request detail with approve and reject buttons">
  <img src="docs/screenshots/reject.png" width="19%" alt="Rejection dialog that requires a reason">
  <img src="docs/screenshots/history.png" width="19%" alt="History of approved and rejected requests">
</p>

Screenshots are from a web build at a phone-sized viewport; the project itself targets Android and iOS.

## Use case

An approver receives requests that live in different back-office systems. Instead of opening each system, they use one app to:

1. See how many requests are pending, approved and rejected.
2. Browse the pending queue, search by title or requester, and filter by status or source.
3. Open a request and read the details for its type (leave, purchase, budget).
4. Approve it after a confirmation step, or reject it with a required reason.
5. Look back at decided requests in the history screen.

## Stack

| Area | Choice |
| --- | --- |
| Framework | Flutter (developed with 3.32) |
| State and dependency injection | Riverpod |
| Navigation | go_router |
| Networking | Dio, connectivity_plus |
| Error handling | `Either` from dartz, typed failures and exceptions |
| Value equality | equatable |

## Structure

```
lib/
  core/        constants, theme, router, network client, errors, shared providers
  features/
    dashboard/         data, domain, presentation
    approval_list/     data, domain, presentation (queue, history, approve and reject)
    approval_detail/   domain, presentation
    auth/              user entity only
```

Within a feature, `presentation` calls use cases in `domain`, and repositories in `data` implement the domain interfaces. The data source behind a repository is picked by a provider, so the UI does not change between mock and real data.

## Run it

```bash
flutter pub get
flutter run
```

The app runs on mock data by default, so no backend is needed. To point it at an API, set `useMockData` to `false` in `lib/core/constants/app_config.dart` and set `baseUrl` in `lib/core/constants/api_constants.dart`. The remote data sources expect:

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/approvals/summary` | dashboard counts |
| GET | `/approvals` | list, with status, source and search filters |
| POST | `/approvals/{id}/approve` | approve |
| POST | `/approvals/{id}/reject` | reject with a reason |

The real-API path has not been tested against a live server.

## Current limitations

- After approving or rejecting, the dashboard counts stay stale until you tap refresh.
- The detail screen receives the item from the list. The detail use cases and repository interface in `approval_detail/domain` are not implemented or called yet.
- The type-specific fields on the detail screen and the list of rejection reasons are hardcoded sample values.
- There is no login; `auth` holds only the user entity.
- The only test is a placeholder.
