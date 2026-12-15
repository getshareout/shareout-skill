# Firmas — electronic signature (envelopes)

Send a ShareOut page or a PDF from Files to people inside or outside the workspace to **sign**,
**approve** or **get a copy**, and keep tamper-evident proof. Design: `docs/signing.md`.

**Words:** it is an *electronic signature* with a *constancia de firma* / *certificado de
finalización*. Never say "digital signature", "firma digital", "certified" or promise a legal
outcome: a *firma digital* (Ley 25.506) needs a licensed certifier, which this is not.

**The signing page exists:** the link in the email (`/s/{token}`) opens a phone-first page in a
browser (code → read the PDF → draw or type → sign, or decline), Spanish by default, English or
Portuguese from the signer's browser. Agents and scripts get the same JSON as before with
`Accept: application/json`. Don't build your own signing page; send people the link.

**The prepare screen exists:** a person sends from Home (**Enviar para firmar** on a page or a PDF in
Files; `/firmas/{env}` for a draft or its status). For an agent the usual call is one: `create_envelope`
with the people and `fields: "auto"` (signature + name + date for each signer at the end of the last
page), then `send_envelope`. Point the person at `/firmas/{env}` if they want to move fields first.
`PATCH /v1/envelopes/{id}` saves a draft (409 `SEND_PENDING` while a send waits for its OK);
`GET /v1/envelopes/{id}/document.pdf` is the frozen PDF. Field boxes are PDF points, origin bottom left;
prefer boxes over page anchors (anchors are listed on the certificate, not stamped).

## Flow

1. `POST /v1/workspaces/{id}/envelopes` — a draft. The document is frozen at once: a page's
   published version rendered to PDF (A4, its print CSS), or a PDF from Files copied as it is (up
   to 10 MB and 100 pages, no password: `422 NOT_A_PDF` / `PDF_ENCRYPTED` / `PDF_TOO_LONG`); its SHA-256
   is recorded. Nothing is sent. A page is sent only by its owner or editors (`403 PAGE_EDIT_REQUIRED`):
   the PDF is made with all of the page's data, as its owner sees it. A page's Knowledge sections are the
   exception: the copy has the "Only the team sees this part" note where each is, and the draft comes back
   with `notices: ["knowledge_sections_left_out"]` — tell the person before sending.
2. `POST /v1/envelopes/{id}/send` — a confirmation (kind `envelope_send`, action key
   `envelope.send`) sealed with the document hash and the people. The sender (or an owner or
   admin) approves it in ShareOut; then each person who signs or approves gets their own link by
   email (`parallel`: everyone; `sequential`: one step after another). `cc` waits for the final copy.
3. The signer opens `/s/{token}`, asks for a 6-digit code (`POST /v1/sign/{token}/code`), verifies
   it (`/verify` → a 30-minute signing session, header `X-Signing-Session`), reads the document
   (a signed 10-minute link) and signs (`/sign`, `consent: true`, a PNG signature up to 200 KB,
   field values) or declines (`/decline`, a reason).
4. When everyone who signs or approves did, the envelope is `completed` (`envelope.completed`).
5. ShareOut makes the **signed PDF** (`envelope.final_ready`): the frozen PDF (hash checked) with
   every value stamped in its box and a footer per page, plus a **certificate of completion** at the
   end (document, envelope id, original SHA-256, sender, times in UTC and local, each signer's
   email, how they verified, IP, device, time and signature, the history, and the check code). It is
   saved as a private file in the sender's Files and emailed to every signer, cc and the sender
   (attached; signers and cc also get their own 30-day link). Fields with an `anchor` are listed on
   the certificate (not placed on the PDF yet).

## The signed copy and the check

- `GET /v1/envelopes/{id}` → `final: { sha256, verify_code, pdf, certificate }` (null until made).
- `GET /v1/envelopes/{id}/final.pdf` and `/certificate.pdf` — the sender, owners and admins;
  `409 NOT_COMPLETED` / `FINAL_NOT_READY` before it exists. The served bytes are checked against
  `final.sha256` (header `X-Document-SHA256`).
- `POST /v1/verify` — public, 60 an hour per client: multipart `file` (≤ 25 MB), `{ "sha256" }` or
  `{ "code" }` → `{ match: true, by, envelope: { id, title, workspace, completed_at, final_sha256,
  verify_code, signers: [{ name, role, signed_at }] } }` or just `{ match: false, by }`. Pages:
  `/verificar` (es) and `/verify` (en) — the file is hashed in the browser, never uploaded.
- The certificate can't contain the final PDF's own hash (it would change the file): the hash
  lives in ShareOut's record, which `/v1/verify` matches.

## Body

```json
{
  "title": "Contrato de servicio",
  "message": "Hola, te paso el contrato para firmar.",
  "source": { "kind": "page", "artifact_id": "art_…" },
  "signers": [
    { "name": "Ana Pérez", "email": "ana@cliente.com" },
    { "name": "Bruno Díaz", "email": "bruno@cliente.com", "role": "approve" },
    { "name": "Contaduría", "email": "conta@cliente.com", "role": "cc" }
  ],
  "fields": [{ "signer": 1, "type": "signature", "page": 1, "x": 60, "y": 90, "w": 180, "h": 40 }],
  "order_mode": "sequential",
  "expires_in_days": 30
}
```

`source` may be `{ "kind": "file", "file_id": "dlv_…" }`. Up to 20 people and 200 fields. A field
is a box on a PDF page (whole PDF points from the bottom-left) or `{ "anchor": "…" }` on a page;
`type` is `signature`, `initials`, `date` (filled with the signing date), `name` (default the
signer's name), `text` or `checkbox`. Without fields each signer signs at the end.

## Rules

- **Who sends:** members who may publish in the workspace; agent tokens never (403).
- **Who reads:** the sender and the workspace's owners and admins; anyone else, and every other
  workspace, gets 404.
- **Statuses:** envelope `draft` → `sent` → `completed`, or `declined` / `voided` / `expired`;
  signer `waiting` → `sent` → `viewed` → `signed`, or `declined`.
- **Reminders:** automatic on day 2 and day 5; `POST /v1/envelopes/{id}/remind` sends a new link
  to everyone who hasn't signed (the old link stops working), at most once an hour and 3 times per
  person (`429 REMIND_LIMIT`).
- **Daily caps:** per rolling 24 h a workspace sends up to 50 envelopes to up to 200 different people
  outside the team (each sender 60 % of that; a workspace younger than 7 days a fifth). Past them,
  `POST …/send` answers `429 SEND_LIMIT_ENVELOPES` / `SEND_LIMIT_ADDRESSES`: try again tomorrow.
- **Void:** `POST /v1/envelopes/{id}/void` `{ reason? }` — every link and session stops at once.
- **Proof:** each step is an `audit_log` entry on the workspace's hash chain (`object_type`
  `envelope`), signatures with IP, device and time; the document hash is checked at send, on
  every view and at signing, and any mismatch stops the flow (`409 DOCUMENT_CHANGED`).
- **Events** (for triggers): `envelope.sent`, `envelope.viewed`, `envelope.signed`,
  `envelope.declined`, `envelope.completed`, `envelope.final_ready`, `envelope.voided`, `envelope.expired`.
- **Notices:** the sender is emailed when someone declines (who and why) and gets the signed copy;
  everyone who had a link is emailed when the envelope is voided.

## Signer errors

| Code | Meaning |
|---|---|
| `404 LINK_INVALID` | Not a link, or replaced by a reminder's newer one |
| `401 SESSION_REQUIRED` | Verify the email code first |
| `400 CODE_MISMATCH` / `429 CODE_TOO_MANY_ATTEMPTS` | Wrong code / 5 tries spent: ask for a new one |
| `429 CODE_TOO_SOON` / `CODE_HOURLY_LIMIT` | 30 s between codes, 6 an hour |
| `400 CONSENT_REQUIRED` / `SIGNATURE_REQUIRED` / `FIELD_REQUIRED` | Missing consent, signature or a required field |
| `409 DOCUMENT_CHANGED` | The document no longer matches its hash |
| `410 ENVELOPE_VOIDED` / `ENVELOPE_EXPIRED` / `ENVELOPE_DECLINED` / `ALREADY_SIGNED` | Closed |

## MCP and assistant

`create_envelope`, `send_envelope` (MCP: `confirm_token`; assistant: a confirmation card),
`envelope_status`, `list_envelopes`, `remind_envelope`, `void_envelope` (MCP: `confirm_token`;
assistant: a confirmation card).
