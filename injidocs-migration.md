### 📋 Actionable Migration Plan for Inji Docs

Here is the condensed, step-by-step blueprint to safely migrate your massive GitBook site from the `mosip/documentation` repo to your new `inji` organization.

---

### Phase 1: Pre-Migration Checklist

* [ ] **Merge Change Requests:** Ensure all active "Change Requests" (draft branches) inside the GitBook editor are merged into the main content. Unmerged drafts will be lost upon disconnection.
* [ ] **Enforce an Editing Freeze:** Tell the team to stop editing in GitBook during this window to avoid any sync conflicts.
* [ ] **Confirm Old Repo is Untouched:** Do **not** delete or alter the existing branch in the `mosip/documentation` repo. This is your ultimate safety net.

---

### Phase 2: Execution (The Forward Sync)

* [ ] **Step 1:** In your new `inji` GitHub organization, create a **completely blank repository** (no README, no `.gitignore`, no license).
* [ ] **Step 2:** Log into GitBook, navigate to your Inji Space integration settings, and **disconnect** the old `mosip/documentation` repo.
* [ ] **Step 3:** Link GitBook to the new, blank repository in your `inji` organization.
* [ ] **Step 4:** GitBook will recognize the repository is empty and trigger a **forward sync**, automatically pushing the entire massive site content from GitBook into the new repo.

---

### Phase 3: Emergency Rollback Plan (If the Sync Fails)

If the new sync times out, errors, or fails due to the site's massive size, you can instantly revert back to normal:

* [ ] **Step 1:** Disconnect the new `inji` repository from GitBook.
* [ ] **Step 2:** Reconnect to the old `mosip/documentation` repository and point to your original branch.
* [ ] **Step 3:** When prompted for the initial sync direction, choose **GitHub ➡️ GitBook**. This will instantly pull the intact, frozen snapshot from the old MOSIP repo and perfectly restore your GitBook space.
