# John Usmanov — Cloud Portfolio

This preserves the existing collage landing page and archive editor. The supplied Supabase project URL, publishable key and admin UID are already configured in `public/index.html`. No secret key or password is included.

## 1. Set up Supabase

1. Open your project at https://supabase.com/dashboard/project/eoldlhtehxnyuatqahnx.
2. In Authentication > Users, verify your email/password account is confirmed and its UID is `3948ba1b-bf46-4f5c-9413-96f27fc954ff`.
3. Open SQL Editor > New query. Paste the entire `setup.sql` file and click Run. The script creates the `portfolio_content` table, private `portfolio-media` storage bucket, and access policies. It seeds both draft and published rows with the previous sample website; rerunning it does not overwrite existing content. Use only in your intended project.
4. In Authentication settings, disable new user signups if you do not need them (the existing admin account remains usable). In Data API settings, ensure the Data API is enabled and the `public` schema is exposed.
5. Check Table Editor > `portfolio_content` for two rows, `draft` and `published`, and Storage for the private bucket `portfolio-media`.

## 2. Deploy through Vercel

1. Extract the ZIP. Create a GitHub repository (private is fine) at https://github.com/new.
2. Upload the extracted files and folders to the repository root; preserve the `public/` folder and `vercel.json`. Commit the files. Do not upload your password, secret API key, or database credentials.
3. Go to https://vercel.com/new and import that repository. Use Framework Preset **Other**, root directory the repository root, output directory **public**. No build command, install command, or environment variables are needed. `vercel.json` defines the static output and `/admin` rewrite.
4. Deploy. Open the production URL Vercel gives you. If deployment protection requires a login for visitors, configure public production access in Vercel settings.
5. In Supabase Authentication > URL Configuration, set Site URL to your production Vercel URL (or custom domain). Password login does not require an OAuth redirect.

## 3. Edit and publish

- Public site: `https://YOUR-PROJECT.vercel.app/`
- Private editor: `https://YOUR-PROJECT.vercel.app/admin`
- Use the email/password from Supabase Authentication. Only the configured UID may write to the database or upload files. The admin login page is reachable publicly, but the editor and private data are not available to anonymous users.
- Site: name, intro, text, email, Substack link and colors.
- Canvas: tile positions, sizes, rotation, desktop/mobile layout and circular graphics.
- Content: categories, images, article links, captions and body text.
- **Save draft** stores the whole current workspace privately. **Publish live** saves and publishes the entire workspace together. Edits are not automatically synced until you click one of these buttons. Visitors see the new version when they load or reload the page. No Vercel redeploy is needed for content changes.
- Click the X to preview the draft, then Edit website to reopen the editor. Open public site to inspect the published version independently.
- Backup: import a JSON export from the old editor, then save or publish to migrate it. Old embedded image data is uploaded to Supabase during saving. JSON exports from the new editor contain cloud image references, not the image files themselves.

## 4. Check before sharing the URL

1. Open the public site in a private/incognito window: demo loads; no edit button.
2. Sign in at `/admin` in your regular browser. Change a visible title and upload a small image. Click Save draft.
3. Reload the admin page: changes should persist. Reload the incognito public page: changes should NOT appear.
4. Click Publish live and reload the public page. Both title and image should appear. Sign out of admin and confirm editing is locked again.
5. Replace demo content before sharing the website.

## Notes and limitations

- Architecture: static HTML/CSS/JS hosted by Vercel, Supabase JS v2 via CDN, Postgres JSONB snapshots, Supabase Auth, private Storage. No separate server or Next.js required.
- The public client uses a publishable key; row-level security enforces ownership independently of the frontend. Storage files are immutable (unique filenames). Only media referenced in published content is eligible for anonymous signed URLs, valid for one hour. Previously issued signed URLs may remain valid until expiry even if an image is unpublished. Avoid putting sensitive material in a public portfolio.
- Uploaded images are resized to a maximum 2400px edge and converted to WebP (animated GIFs become still images). Direct external image URLs also work, subject to the source host. The bucket caps objects at 8 MB. Removed or abandoned uploads remain in storage; manually clean unreferenced files from Supabase if necessary, taking care not to delete images still referenced in either version.
- One draft and one published snapshot, not per-entry drafts or revision history. Do not edit concurrently in two tabs/devices: the last save wins. Changes to design code still require a Vercel redeploy. Substack articles are manually linked; no feed sync.
- The original sample artwork and article titles remain until you replace them. The source reference's licensing has not been independently verified.
- JavaScript syntax checked. Live Supabase authentication, database policies, uploads and deployment require the setup above and have not been verified against your project from this environment.
