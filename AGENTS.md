# Project conventions
- Define brand colors, glass surface treatments, gradients, and shadows in global CSS and expose semantic Tailwind tokens so both themes remain consistent.
- Use the shared Button for updated interactive controls; compose motion around controls rather than duplicating button styling.- Each site section is its own route rendered inside src/components/Layout.tsx (header, footer, chatbot, loader); non-home pages are lazy-loaded so first load stays fast.
- Store uploaded portfolio images as bucket-prefixed object paths in projects.image_url and resolve expiring display URLs in the shared projects query; private storage permits visitor reads only for images referenced by publicly visible projects.
