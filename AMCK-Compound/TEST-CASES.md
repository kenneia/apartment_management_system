# AMCK Compound - Test Cases

Fill the **Result** column with Pass / Fail while testing. "Today" below is the day you run the test.
Use two tenants with real email addresses you can open (for the email tests).

## T1 - Input limits
| # | Steps | Expected | Result |
|---|---|---|---|
| 1.1 | Units > Add Unit. Type unit number `1000` | Only 3 characters can be typed; a pattern error appears if 4 digits are pasted |  |
| 1.2 | Unit number `abc` or `101A` | Form error: digits only, 1 to 999 |  |
| 1.3 | Bedrooms `11`, then bathrooms `11`, floors `11` | Form error (maximum 10) |  |
| 1.4 | Direct API call: `POST units.php` with `{"number":"1000000","rent":5000}` | HTTP 400 "Unit number must be digits only, from 1 to 999" |  |
| 1.5 | Direct API call with `"bedrooms":11` | HTTP 400 "Bedrooms must be a whole number from 0 to 10." |  |
| 1.6 | Add unit `101`, bedrooms `2`, bathrooms `1`, rent `5000` | Unit is created |  |

## T2 - Add Unit and rent edit
| # | Steps | Expected | Result |
|---|---|---|---|
| 2.1 | Open Add Unit | No due date field and no occupancy field; rent amount is present |  |
| 2.2 | Save the new unit | It appears as **Vacant** with no due date |  |
| 2.3 | Rent & Payments (occupied unit) > Edit Rent | The form has only the rent amount |  |

## T3 - Due date logic
| # | Steps | Expected | Result |
|---|---|---|---|
| 3.1 | Add Tenant, choose vacant unit 101 | **Move-in Date** field (mm/dd/yyyy) is shown and required |  |
| 3.2 | Add Sophia with move-in date `12/14/2026` | Unit becomes Occupied; due date is the 14th; **Next Due is January 14, 2027** |  |
| 3.3 | Add Tenant, choose unit 101 again (Rich) | Move-in field is hidden; the unit's due date is shown read-only |  |
| 3.4 | Add Rich | Rich inherits the 14th |  |
| 3.5 | Direct API: add a third tenant to unit 101 with `"dueDay":20` | Due day is ignored; still the 5th |  |
| 3.6 | Edit Rich: change due day to `10` (note "changes the due date for all tenants" is shown) | Sophia's due date also becomes the 10th |  |

## T4 - Payments: advance and shared status
| # | Steps | Expected | Result |
|---|---|---|---|
| 4.1 | Mark unit 101 as paid for the first time | Dialog says "Record Advance Payment" of P5,000 and that the next due date **stays** (January 14, 2027) |  |
| 4.1a | After the advance, look at Rent & Payments | Status Paid; **Next Due is unchanged**; payment history shows Covered Date = the move-in date |  |
| 4.1b | When the next due date arrives | Button changes from "Record Advance" to **"Mark as Paid"**; paying moves Next Due one month ahead (February 14, 2027) |  |
| 4.2 | Open Payment History | One row: type **Advance**, amount **P5,000** for rent P5,000 |  |
| 4.3 | Check Sophia and Rich | Both show **Paid** with the same due date |  |
| 4.4 | Add a third tenant to the paid unit | Shown as Paid until the same due date; no new payment row |  |
| 4.5 | Try to mark the paid unit as paid again (API or second tab) | Rejected: "already paid until ..." |  |
| 4.6 | Pay again after the due date | Type **Monthly** |  |
| 4.7 | Unit whose due date is today (advance already paid) | Status **Pending**; the day after, **Overdue** |  |
| 4.8 | Move-in date is in the past, advance not recorded | Status **Overdue**; balance = advance + each monthly rent already due |  |
| 4.9 | Move-in date is today or in the future, advance not recorded | Status **Pending**, balance P0 |  |
| 4.10 | Record the advance of an overdue unit | Next Due unchanged; status becomes Paid if Next Due is still ahead, otherwise stays Overdue for the remaining rent |  |

## T5 - Branded emails
| # | Steps | Expected | Result |
|---|---|---|---|
| 5.1 | First payment (advance) on a unit with 2 tenants | **Both** tenants get a Welcome email: unit number, amount received, covered date, next due date, profile link |  |
| 5.2 | Add a tenant to the already-paid unit | New tenant gets a Welcome email stating the unit is already paid, their due date, profile link; it does NOT say they paid |  |
| 5.3 | Add a tenant to a unit with no payment yet | No email now; they receive the welcome when the first payment is recorded |  |
| 5.4 | Second payment on the unit | Each tenant gets a **receipt** with the profile link |  |
| 5.5 | Look at every email | Pink header "AMCK Compound", footer "This email was sent by AMCK Compound's Apartment Management System. Please do not reply.", sender name "AMCK Compound" |  |
| 5.6 | Remove `BREVO_API_KEY` and mark a unit paid | Payment is still saved; a toast explains the email failed |  |

## T6 - Profile link
| # | Steps | Expected | Result |
|---|---|---|---|
| 6.1 | Units page / unit details | No "Generate Tenant Link" button anywhere |  |
| 6.2 | Open the link from an email in a private window (not logged in) | Page opens: unit, tenant names with mobile and email, rent, due date, status, payment history |  |
| 6.3 | Make a payment, then refresh the link | Page shows the new data (live) |  |
| 6.4 | Remove all tenants of the unit, reopen the old link | "Link not valid" |  |
| 6.5 | Change the token in the URL | "Link not valid" |  |

## T7 - Unit pictures
| # | Steps | Expected | Result |
|---|---|---|---|
| 7.1 | Add Unit with 3 large photos | Thumbnails with remove buttons are shown |  |
| 7.2 | Choose 11 pictures in total | Error message; the extra pictures are not added |  |
| 7.3 | Save with 10 pictures | Unit is created, then pictures upload one by one |  |
| 7.4 | Direct API: upload an 11th picture | HTTP 400 "at most 10 pictures" |  |
| 7.5 | Unit details | Slideshow with previous/next, dots and swipe on a phone |  |
| 7.6 | Unit with no pictures | Placeholder is shown |  |
| 7.7 | Edit Unit: remove one picture, add another | Changes are saved |  |
| 7.8 | Restart the Render service, reopen the unit | Pictures are still there |  |

## T8 - Share button
| # | Steps | Expected | Result |
|---|---|---|---|
| 8.1 | Unit details > Share | Link is copied |  |
| 8.2 | Open it in a private window | Slideshow, unit number, floors, bedrooms, bathrooms, notes, rent, Vacant/Occupied |  |
| 8.3 | Look at the page and its network responses | No tenant names, contacts, payments or due dates |  |

## T9 - Tenant history
| # | Steps | Expected | Result |
|---|---|---|---|
| 9.1 | Delete Sophia | She leaves the Tenants list |  |
| 9.2 | Unit details > Tenant History | Sophia appears with contact, moved-in and moved-out dates and her unit's payments during her stay |  |
| 9.2a | Add a first tenant with a move-in date later than today, then delete them | History shows the **move-in date you entered**, not the day you added them |  |
| 9.3 | Delete the last tenant | Unit becomes Vacant; due date and Paid status are cleared |  |
| 9.4 | Add a new first tenant and pay | The new first payment is an **Advance** again |  |

## T10 - Delete confirmation for overdue tenants
| # | Steps | Expected | Result |
|---|---|---|---|
| 10.1 | Delete a tenant whose unit is Overdue | Dialog: "[name] has an outstanding/unpaid balance. Are you sure you want to delete them? They will be removed from the tenant list and saved in the unit's tenant history." |  |
| 10.2 | Delete a tenant of a Paid unit | "Delete [name]? They will be removed from the tenant list and saved in the unit's tenant history." |  |
| 10.3 | Tick several tenants (none with a balance), Delete Selected | One dialog: "Delete [name], [name]? They will be removed ..." |  |
| 10.4 | Tick several tenants, some with a balance | First dialog lists only the tenants WITHOUT a balance; then a second dialog lists those WITH a balance |  |
| 10.5 | Cancel the first dialog | Those tenants stay; the second dialog still appears for the tenants with a balance |  |
| 10.6 | Confirm both | All confirmed tenants leave the list and appear in their unit's tenant history; a unit that loses its last tenant becomes Vacant |  |

## T10b - Dashboard months and early advance (QA Part II)

| # | Step | Expected | Pass |
|---|---|---|---|
| 10b.1 | Open the Dashboard | No "Remaining / Uncollected" card; 8 cards |  |
| 10b.2 | Add a tenant with a move-in date next month, open the Dashboard | That unit is NOT in Occupied, Pending or Expected Rent (it counts once that month arrives) |  |
| 10b.3 | The heading "Overview for [Month Year]" | Plain text, not clickable |  |
| 10b.6 | Add a tenant with a move-in date later than today, click Record Advance | Dialog says the move-in date will become today and shows the new next due date |  |
| 10b.7 | Confirm it | Move-in date = today; due day = today's day; Next Due = one month after today; unit is Paid and counts in this month's Expected Rent and Collected |  |
| 10b.8 | Delete that tenant the same day | Tenant History shows today to today (not the old future date) |  |
| 10b.9 | Open a vacant unit that had a tenant | No unit-level "Payment History" section; the payment appears only inside the tenant's history |  |
| 10b.10 | Move a new tenant into that unit | Its Payment History starts empty (the old tenant's payments are not repeated) |  |

## T10c - Unit details and deposit

| # | Step | Expected | Pass |
|---|---|---|---|
| 10c.1 | Add Unit | Floors says "(1 to 10)" and rejects 0; Floors, Bedrooms, Bathrooms are required |  |
| 10c.2 | Add Unit | Dropdowns: "Does this unit have a sink?", "...laundry area?", "Does this unit require a 1-month deposit?" (Yes/No) |  |
| 10c.3 | Save the unit, open its details | Sink, Laundry Area and 1-Month Deposit are shown |  |
| 10c.4 | Add Tenant to a vacant unit that requires a deposit | First-tenant hint reads "This is the first tenant for this unit..."; a Deposit Amount appears, filled with the unit's rent |  |
| 10c.5 | Add Tenant to a vacant unit that does NOT require a deposit | No deposit field |  |
| 10c.6 | Add a second tenant to the deposit unit | No input; the unit's deposit is shown read-only |  |
| 10c.7 | Rent & Payments, that unit (advance NOT recorded yet) | Deposit column shows the amount + Unpaid; buttons: Record Advance, Edit Rent. **No Record Deposit button yet** |  |
| 10c.7a | Record the advance | The **Record Deposit** button now appears, right after the payment button |  |
| 10c.8 | Click Record Deposit and confirm | Deposit shows Paid; a "Deposit" row appears in Payment History (no covered date); tenants get a receipt email |  |
| 10c.9 | Check the Dashboard and the due date | Unchanged: the deposit is not rent |  |
| 10c.10 | Open each tenant (Tenants page) and the tenant's email link | Deposit amount and status shown for every tenant of the unit |  |
| 10c.11 | Payment History page | Footer shows "Total rent" and "Deposits" separately |  |
| 10c.12 | Try to record the deposit twice | Blocked (button gone; server also refuses) |  |
| 10c.13 | Delete ONE of two tenants of the unit | The remaining tenant still sees the deposit (amount and status) |  |
| 10c.14 | Delete the last tenant | Unit becomes Vacant and its deposit is cleared. Nothing about refunds is shown anywhere |  |

## T10d - Account menu and forgot password (QA Part III)

| # | Step | Expected | Pass |
|---|---|---|---|
| 10d.1 | Look at the top bar | Tabs: Dashboard, Units, Tenants, Rent & Payments, Payment History, then ONE "Account" button. No Change Email / Change Password / Log out buttons next to the tabs |  |
| 10d.2 | Click Account | A dropdown lists Change Email, Change Password, Log out. Click outside or press Esc to close it |  |
| 10d.3 | Open Change Password, click outside the window, press Esc | The window stays open. It closes only with the X or Cancel |  |
| 10d.4 | Change Password > Forgot password? > Send Code | A 6-digit code arrives at the landlord email; no need to log out or type the email |  |
| 10d.5 | Enter the code and a new password | "Password reset. You are still logged in."; the next page works without logging in again |  |
| 10d.6 | Change Email > Forgot password? and finish the reset | You return to the Change Email window and can continue with the new password |  |
| 10d.7 | Payment History (page, unit details, tenant profile) and the welcome / receipt emails | The column / label says "Covered date" (not "Covered due date") |  |
| 10d.8 | On a phone, open the menu (hamburger) then Account | The three items are listed inside the menu |  |

## T11 - Password
| # | Steps | Expected | Result |
|---|---|---|---|
| 11.1 | Empty `landlord` table, open the site | Setup form (email, password, confirm) |  |
| 11.2 | Complete setup, log out, log in | Works; `amck123` does not work |  |
| 11.3 | Direct API: call `action=setup` again | HTTP 409 |  |
| 11.4 | Change Password (current, new, confirm) | Works; old password no longer works |  |
| 11.5 | Forgot password with the saved email | Branded email with a 6-digit code |  |
| 11.6 | Forgot password with a different email | Same generic message, no email sent |  |
| 11.7 | Enter a **wrong** code | "Invalid or expired code." |  |
| 11.8 | Wrong code 5 times, then the right one | Code is dead; request a new one |  |
| 11.9 | Wait more than 10 minutes, enter the code | "Invalid or expired code." |  |
| 11.10 | Correct code and new password | Password is reset; old password fails; the code cannot be reused |  |
| 11.11 | 5 wrong login passwords | Temporary lockout message |  |

## T12 - Jobs
| # | Steps | Expected | Result |
|---|---|---|---|
| 12.1 | Run `job=due` with `date` = the day before a unit's due date | Each tenant of that unit gets exactly one email |  |
| 12.2 | Run the same command again | Nobody gets a second email ("SKIP already reminded") |  |
| 12.3 | `job=due&dry_run=1` | Lists who would be emailed; nothing is sent; no log row is created |  |
| 12.4 | `job=overdue` for an overdue unit | Tenants get a notice; the landlord gets a summary; running again the same week sends nothing; 7 days later it sends again |  |
| 12.5 | `job=summary` | Landlord receives the report: collected, uncollected, overdue units with balance and days overdue, units due within 7 days, occupied and vacant counts |  |
| 12.6 | Compare the report with the Dashboard | Same totals |  |
| 12.7 | `SELECT * FROM job_runs` | One row per run, including dry runs |  |
| 12.8 | Call run.php with a wrong or missing key | HTTP 403 |  |

## T13 - Deployment
| # | Steps | Expected | Result |
|---|---|---|---|
| 13.1 | Run `schema.hosted.sql` on an empty database | All tables are created |  |
| 13.2 | Run `migrate-to-v2.sql` on an old database | Existing units, tenants and payments are kept; first payments become Advance |  |
| 13.3 | Deploy backend on Render and frontend on Vercel | Login, dashboard, emails and pictures work on the live sites |  |
