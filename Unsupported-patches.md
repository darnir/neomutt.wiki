This is a list of (yet) unsupported patches in NeoMutt and where I first found them:

* Forgotten Attachments: https://aur.archlinux.org/packages/mutt-kiss/ : Locally rebased
* ~~GPG noname->signature.asc : https://aur.archlinux.org/packages/mutt-kiss/~~
* Collapse flagged messages: https://aur.archlinux.org/cgit/aur.git/tree/collapse-flagged.patch?h=muddy-mutt
* Dotted sidebar indent: https://aur.archlinux.org/cgit/aur.git/tree/sidebar-dotted.patch?h=muddy-mutt
* Sidebar UTF8: https://aur.archlinux.org/cgit/aur.git/tree/sidebar-utf8.patch?h=muddy-mutt : I think this patch needs major rework. This looks like a hack job right now
* Mutt-patched (https://aur.archlinux.org/cgit/aur.git/tree/?h=mutt-patched) has a bunch of debian patches that can be applied

Potential Bugfixes:

* https://aur.archlinux.org/cgit/aur.git/tree/mutt-unmailbox.patch?h=muddy-mutt : Looks like a potential memory leak fix. Must check against NeoMutt
* https://aur.archlinux.org/cgit/aur.git/tree/sidebar-drawing-fix.patch?h=muddy-mutt : Seems to fix some issues with sidebar. Don't remember seeing these issues or these changes when I was maintaining sidebar. Must re-check.

Mutt addons and Tools:

* Mutt ICS: https://github.com/dmedvinsky/mutt-ics#commit=401e6d6
