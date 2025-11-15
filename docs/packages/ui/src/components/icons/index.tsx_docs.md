# index.tsx

## File Metadata
- **Type**: Text file
- **Path**: `packages/ui/src/components/icons/index.tsx`
- **Extension**: .tsx
- **Size**: 231,908 characters, 18,904 words, 3,668 lines
- **Language**: typescript

## Original Source

```typescript
import {
    AlignBottomIcon,
    AlignCenterHorizontallyIcon,
    AlignCenterVerticallyIcon,
    AlignLeftIcon,
    AlignRightIcon,
    AlignTopIcon,
    ArrowDownIcon,
    ArrowLeftIcon,
    ArrowRightIcon,
    ArrowUpIcon,
    BorderAllIcon,
    BorderBottomIcon,
    BorderDashedIcon,
    BorderDottedIcon,
    BorderLeftIcon,
    BorderRightIcon,
    BorderSolidIcon,
    BorderTopIcon,
    BoxIcon,
    BoxModelIcon,
    ButtonIcon,
    ChatBubbleIcon,
    CheckCircledIcon,
    CheckIcon,
    CheckboxIcon,
    ChevronDownIcon,
    ChevronRightIcon,
    ChevronUpIcon,
    CircleBackslashIcon,
    CircleIcon,
    ClipboardCopyIcon,
    ClipboardIcon,
    CodeIcon,
    CommitIcon,
    ComponentInstanceIcon,
    CopyIcon,
    CornerTopLeftIcon,
    CornersIcon,
    CounterClockwiseClockIcon,
    Cross1Icon,
    Cross2Icon,
    CrossCircledIcon,
    CubeIcon,
    CursorArrowIcon,
    DesktopIcon,
    DotsHorizontalIcon,
    DotsVerticalIcon,
    DownloadIcon,
    DragHandleDots2Icon,
    DropdownMenuIcon,
    EnvelopeClosedIcon,
    ExclamationTriangleIcon,
    ExitIcon,
    ExternalLinkIcon,
    EyeClosedIcon,
    EyeOpenIcon,
    FileIcon,
    FrameIcon,
    GearIcon,
    GitHubLogoIcon,
    GlobeIcon,
    GroupIcon,
    HandIcon,
    ImageIcon,
    InfoCircledIcon,
    InputIcon,
    KeyboardIcon,
    LaptopIcon,
    Link2Icon,
    LinkNone1Icon,
    ListBulletIcon,
    LockClosedIcon,
    LockOpen1Icon,
    MagicWandIcon,
    MagnifyingGlassIcon,
    MinusCircledIcon,
    MinusIcon,
    MixerHorizontalIcon,
    MixerVerticalIcon,
    MobileIcon,
    MoonIcon,
    Pencil1Icon,
    Pencil2Icon,
    PersonIcon,
    PilcrowIcon,
    PinLeftIcon,
    PinRightIcon,
    PlusCircledIcon,
    PlusIcon,
    QuestionMarkCircledIcon,
    ReloadIcon,
    ResetIcon,
    RowSpacingIcon,
    ScissorsIcon,
    SectionIcon,
    ShadowIcon,
    Share2Icon,
    SizeIcon,
    SketchLogoIcon,
    SpaceBetweenHorizontallyIcon,
    SpaceBetweenVerticallyIcon,
    SquareIcon,
    SunIcon,
    TextAlignCenterIcon,
    TextAlignLeftIcon,
    TextAlignRightIcon,
    TextIcon,
    TokensIcon,
    TrashIcon,
    UploadIcon,
    VideoIcon,
    ViewGridIcon,
    ViewHorizontalIcon,
    ViewVerticalIcon,
} from '@radix-ui/react-icons';
import {
    CreditCardIcon,
    ListCheckIcon,
    MailXIcon,
    MessageSquareIcon,
    SquareCheckIcon,
    SquareXIcon,
} from 'lucide-react';
import { cn } from '../../utils';
import H1Icon from './header-level-icons/h1Icon';
import H2Icon from './header-level-icons/h2Icon';
import H3Icon from './header-level-icons/h3Icon';
import H4Icon from './header-level-icons/h4Icon';
import H5Icon from './header-level-icons/h5Icon';
import H6Icon from './header-level-icons/h6Icon';

export interface IconProps {
    className?: string;
    [key: string]: any;
}

export const Icons = {
    OnlookLogo: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            viewBox="0 0 22 22"
            fill="none"
            className={className}
            {...props}
        >
            <g clipPath="url(#clip0_2707_69355)">
                <mask
                    id="mask0_2707_69355"
                    style={{ maskType: 'alpha' }}
                    maskUnits="userSpaceOnUse"
                    x="0"
                    y="0"
                    width="23"
                    height="22"
                >
                    <circle
                        cx="11.0078"
                        cy="11"
                        r="11"
                        fill="black"
                        style={{ fill: 'black', fillOpacity: 1 }}
                    />
                </mask>
                <g mask="url(#mask0_2707_69355)">
                    <path
                        fillRule="evenodd"
                        clipRule="evenodd"
                        d="M16.737 20.3969C19.9024 18.4654 22.0156 14.9795 22.0156 11C22.0156 4.92487 17.0908 0 11.0156 0C4.94049 0 0.015625 4.92487 0.015625 11C0.015625 13.6014 0.918657 15.9919 2.42835 17.8751L6.43945 14.6732V10.2135V8.20775L3.9857 5.75391H6.43945H15.6693C16.5441 5.75391 17.2533 6.46309 17.2533 7.33791V10.1708C16.4269 9.5987 15.8319 9.13852 15.8319 9.13852L13.0395 10.8308L17.8203 14.8924L16.737 20.3969ZM11.3203 6.98584H14.6616C14.6616 6.98584 14.7871 8.37687 12.9594 8.37687C11.3203 6.98574 11.3203 6.98584 11.3203 6.98584Z"
                        fill="#F7F7F7"
                        style={{ fill: '#F7F7F7', fillOpacity: 1 }}
                    />
                </g>
                <path
                    fillRule="evenodd"
                    clipRule="evenodd"
                    d="M2.42188 17.8751L6.43297 14.6732V10.2135V8.20775L3.97922 5.75391H6.43297H15.6628C16.5376 5.75391 17.2468 6.46309 17.2468 7.33791V10.1708C16.4204 9.5987 15.8254 9.13852 15.8254 9.13852L13.0331 10.8308L17.8138 14.8924L16.7305 20.3969C15.0635 21.414 13.1048 22 11.0091 22C7.53543 22 4.43779 20.3898 2.42188 17.8751ZM11.3138 6.98584H14.6552C14.6552 6.98584 14.7806 8.37687 12.9529 8.37687C11.3138 6.98574 11.3138 6.98584 11.3138 6.98584Z"
                    fill="#202123"
                    style={{ fill: '#202123', fillOpacity: 1 }}
                />
                <mask id="path-4-inside-1_2707_69355" fill="white">
                    <path d="M22.0078 11C22.0078 17.0751 17.0829 22 11.0078 22C4.93268 22 0.0078125 17.0751 0.0078125 11C0.0078125 4.92487 4.93268 0 11.0078 0C17.0829 0 22.0078 4.92487 22.0078 11Z" />
                </mask>
                <path
                    d="M21.1484 11C21.1484 16.6005 16.6083 21.1406 11.0078 21.1406V22.8594C17.5576 22.8594 22.8672 17.5498 22.8672 11H21.1484ZM11.0078 21.1406C5.4073 21.1406 0.867188 16.6005 0.867188 11H-0.851562C-0.851562 17.5498 4.45806 22.8594 11.0078 22.8594V21.1406ZM0.867188 11C0.867188 5.39949 5.4073 0.859375 11.0078 0.859375V-0.859375C4.45806 -0.859375 -0.851562 4.45025 -0.851562 11H0.867188ZM11.0078 0.859375C16.6083 0.859375 21.1484 5.39949 21.1484 11H22.8672C22.8672 4.45025 17.5576 -0.859375 11.0078 -0.859375V0.859375Z"
                    fill="#F7F7F7"
                    style={{ fill: '#F7F7F7', fillOpacity: 1 }}
                    mask="url(#path-4-inside-1_2707_69355)"
                />
            </g>
            <defs>
                <clipPath id="clip0_2707_69355">
                    <rect
                        width="22"
                        height="22"
                        fill="white"
                        style={{ fill: 'white', fillOpacity: 1 }}
                    />
                </clipPath>
            </defs>
        </svg>
    ),
    OnlookIcon: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width={22}
            height={22}
            fill="none"
            className={className}
            {...props}
        >
            <g clipPath="url(#clip0_2707_69355)">
                <mask
                    id="mask0_2707_69355"
                    style={{ maskType: 'alpha' }}
                    maskUnits="userSpaceOnUse"
                    x="0"
                    y="0"
                    width="23"
                    height="22"
                >
                    <circle
                        cx="11.0078"
                        cy="11"
                        r="11"
                        fill="black"
                        style={{ fill: 'black', fillOpacity: 1 }}
                    />
                </mask>
                <g mask="url(#mask0_2707_69355)">
                    <path
                        fillRule="evenodd"
                        clipRule="evenodd"
                        d="M16.737 20.3969C19.9024 18.4654 22.0156 14.9795 22.0156 11C22.0156 4.92487 17.0908 0 11.0156 0C4.94049 0 0.015625 4.92487 0.015625 11C0.015625 13.6014 0.918657 15.9919 2.42835 17.8751L6.43945 14.6732V10.2135V8.20775L3.9857 5.75391H6.43945H15.6693C16.5441 5.75391 17.2533 6.46309 17.2533 7.33791V10.1708C16.4269 9.5987 15.8319 9.13852 15.8319 9.13852L13.0395 10.8308L17.8203 14.8924L16.737 20.3969ZM11.3203 6.98584H14.6616C14.6616 6.98584 14.7871 8.37687 12.9594 8.37687C11.3203 6.98574 11.3203 6.98584 11.3203 6.98584Z"
                        className={className}
                        style={{ fillOpacity: 1 }}
                    />
                </g>
                <mask id="path-4-inside-1_2707_69355" fill="white">
                    <path d="M22.0078 11C22.0078 17.0751 17.0829 22 11.0078 22C4.93268 22 0.0078125 17.0751 0.0078125 11C0.0078125 4.92487 4.93268 0 11.0078 0C17.0829 0 22.0078 4.92487 22.0078 11Z" />
                </mask>
            </g>
            <defs>
                <clipPath id="clip0_2707_69355">
                    <rect
                        width="22"
                        height="22"
                        fill="white"
                        style={{ fill: 'white', fillOpacity: 1 }}
                    />
                </clipPath>
            </defs>
        </svg>
    ),
    OnlookTextLogo: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width="139"
            height="17"
            viewBox="0 0 139 17"
            fill="none"
            className={cn('w-auto h-auto preserve-aspect-ratio dark:invert', className)}
            {...props}
        >
            <path
                d="M26.7578 16.502V4.40195H28.7485L43.3051 15.4019H44.7981V3.30195"
                stroke="black"
                style={{ stroke: 'black', strokeOpacity: 1 }}
                strokeWidth="2.73715"
            />
            <path
                d="M50.7734 3.30237V15.4023L67.0719 15.4023"
                stroke="black"
                style={{ stroke: 'black', strokeOpacity: 1 }}
                strokeWidth="2.73715"
            />
            <rect
                x="2"
                y="4.62305"
                width="19.4089"
                height="10.56"
                rx="5.27999"
                stroke="black"
                style={{ stroke: 'black', strokeOpacity: 1 }}
                strokeWidth="2.73715"
            />
            <rect
                x="69.6797"
                y="4.62305"
                width="19.4089"
                height="10.56"
                rx="5.27999"
                stroke="black"
                style={{ stroke: 'black', strokeOpacity: 1 }}
                strokeWidth="2.73715"
            />
            <rect
                x="94.0703"
                y="4.62305"
                width="19.4089"
                height="10.56"
                rx="5.27999"
                stroke="black"
                style={{ stroke: 'black', strokeOpacity: 1 }}
                strokeWidth="2.73715"
            />
            <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M120.823 10.3906V16.502H118.086V9.022V3.30204H120.823V7.65343H128.075L133.781 3.30213H138.295L130.657 9.126L138.583 16.502H134.565L127.999 10.3906H120.823ZM137.735 0.442137L137.66 0.34375L137.531 0.442137H137.735Z"
                fill="black"
                style={{ fill: 'black', fillOpacity: 1 }}
            />
        </svg>
    ),
    GoogleLogo: ({ className, ...props }: IconProps) => (
        <svg
            width="24"
            height="24"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"
                fill="#4285F4"
            />
            <path
                d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-2.86 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"
                fill="#34A853"
            />
            <path
                d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"
                fill="#FBBC05"
            />
            <path
                d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"
                fill="#EA4335"
            />
            <path d="M1 1h22v22H1z" fill="none" />
        </svg>
    ),
    ZedLogo: ({ className, ...props }: IconProps) => (
        <svg
            width="16"
            height="16"
            viewBox="0 0 16 16"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <defs>
                <linearGradient
                    gradientUnits="userSpaceOnUse"
                    x1="7.977"
                    y1="7.927"
                    x2="7.977"
                    y2="9.45"
                    id="gradient-0"
                    spreadMethod="pad"
                    gradientTransform="matrix(1.251512, 0.003243, -0.002837, 1.096434, -1.931147, 0.733313)"
                >
                    <stop offset="0" style={{ stopColor: 'rgb(42, 43, 43)' }}></stop>
                    <stop offset="0.611" style={{ stopColor: 'rgb(154, 155, 154)' }}></stop>
                    <stop offset="1" style={{ stopColor: 'rgb(154, 155, 154)' }}></stop>
                </linearGradient>
                <linearGradient
                    gradientUnits="userSpaceOnUse"
                    x1="6.765"
                    y1="5"
                    x2="6.765"
                    y2="10.438"
                    id="gradient-1"
                    gradientTransform="matrix(1.250362, 0, 0, 1.250362, -0.625671, 0.869228)"
                >
                    <stop offset="0" style={{ stopColor: 'rgb(47, 46, 47)' }}></stop>
                    <stop offset="0.848" style={{ stopColor: 'rgb(154, 155, 154)' }}></stop>
                    <stop offset="1" style={{ stopColor: 'rgb(154, 155, 154)' }}></stop>
                </linearGradient>
                <linearGradient
                    gradientUnits="userSpaceOnUse"
                    x1="6.914"
                    y1="3.106"
                    x2="6.914"
                    y2="12.481"
                    id="gradient-2"
                    gradientTransform="matrix(1.249201, 0, 0, 1.24825, -0.615701, 0.901788)"
                >
                    <stop offset="0" style={{ stopColor: 'rgb(46, 47, 47)' }}></stop>
                    <stop offset="0.914" style={{ stopColor: 'rgb(154, 155, 154)' }}></stop>
                    <stop offset="1" style={{ stopColor: 'rgb(154, 155, 154)' }}></stop>
                </linearGradient>
            </defs>
            <path
                d="M 1.425 2.419 C 1.167 2.419 0.957 2.629 0.957 2.888 L 0.957 13.2 L 0.019 13.2 L 0.019 2.888 C 0.019 2.111 0.649 1.481 1.425 1.481 L 13.985 1.481 C 14.611 1.481 14.925 2.239 14.482 2.682 L 6.747 10.417 L 5.809 11.354 L 4.198 12.966 L 3.26 13.903 L 1.62 15.544 L 1.054 16.481 C 0.427 16.481 0.114 15.724 0.557 15.281 L 8.263 7.575 L 6.113 7.575 L 6.113 8.513 L 5.175 8.513 L 5.175 7.341 C 5.175 6.952 5.49 6.638 5.879 6.638 L 9.2 6.638 L 10.841 4.997 L 3.535 4.997 L 3.535 10.856 L 2.597 10.856 L 2.597 4.997 C 2.597 4.479 3.017 4.06 3.535 4.06 L 11.778 4.06 L 13.419 2.419 L 1.425 2.419 Z"
                style={{ fillOpacity: 1, fill: 'rgb(155, 154, 154)' }}
            ></path>
            <path
                d="M 5.78 11.381 L 6.719 10.442 L 8.9 10.442 L 8.9 9.475 L 9.839 9.475 L 9.839 10.678 C 9.839 11.067 9.524 11.381 9.136 11.381 L 5.78 11.381 Z"
                style={{ fill: 'url(#gradient-0)', fillOpacity: 1 }}
            ></path>
            <path
                d="M 3.242 13.92 L 4.18 12.983 L 11.488 12.983 L 11.488 7.121 L 12.426 7.121 L 12.426 12.983 C 12.426 13.5 12.006 13.92 11.488 13.92 L 3.242 13.92 Z"
                style={{ fillOpacity: 1, fill: 'url(#gradient-1)' }}
            ></path>
            <path
                d="M 1.043 16.481 C 1.611 15.56 1.611 15.548 1.611 15.548 L 13.594 15.548 C 13.853 15.548 14.062 15.336 14.062 15.079 L 14.062 4.78 L 15 4.78 L 15 15.079 C 15 15.854 14.372 16.481 13.594 16.481 L 1.043 16.481 Z"
                style={{ fillOpacity: 1, fill: 'url(#gradient-2)' }}
            ></path>
        </svg>
    ),
    VSCodeLogo: ({ className, ...props }: IconProps) => (
        <svg
            width="16"
            height="16"
            viewBox="0 0 16 16"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <g clipPath="url(#clip0_3223_92782)">
                <mask
                    id="mask0_3223_92782"
                    style={{ maskType: 'alpha' }}
                    maskUnits="userSpaceOnUse"
                    x="0"
                    y="0"
                    width="15"
                    height="16"
                >
                    <path
                        fillRule="evenodd"
                        clipRule="evenodd"
                        d="M10.6368 15.397C10.873 15.489 11.1307 15.4831 11.3692 15.3684L14.4574 13.8824C14.7819 13.7262 14.9883 13.3978 14.9883 13.0375V2.96141C14.9883 2.60109 14.7819 2.27267 14.4574 2.11652L11.3692 0.630468C11.0562 0.479886 10.69 0.516769 10.4153 0.716446C10.3761 0.744972 10.3387 0.77682 10.3036 0.811917L4.39154 6.20562L1.81636 4.25085C1.57664 4.06887 1.24133 4.0838 1.01868 4.28631L0.192736 5.03763C-0.0796016 5.28537 -0.0799137 5.71382 0.192061 5.96195L2.42534 7.99941L0.192061 10.0369C-0.0799137 10.285 -0.0796016 10.7135 0.192736 10.9612L1.01868 11.7125C1.24133 11.915 1.57664 11.93 1.81636 11.748L4.39154 9.7932L10.3036 15.1869C10.3972 15.2805 10.507 15.351 10.6251 15.397ZM11.2406 4.59425L6.75464 7.99941L11.2406 11.4046V4.59425Z"
                        fill="white"
                        style={{ fill: 'white', fillOpacity: 1 }}
                    />
                </mask>
                <g mask="url(#mask0_3223_92782)">
                    <path
                        d="M14.4666 2.11871L11.3759 0.630613C11.0182 0.458365 10.5907 0.531023 10.3099 0.811781L0.192185 10.0368C-0.0799555 10.2849 -0.0796426 10.7133 0.19286 10.9611L1.01931 11.7124C1.24209 11.9149 1.5776 11.9298 1.81747 11.7479L14.0015 2.50477C14.4103 2.19467 14.9974 2.48621 14.9974 2.99929V2.96341C14.9974 2.60326 14.7911 2.27495 14.4666 2.11871Z"
                        fill="#787878"
                        style={{ fill: 'color(display-p3 0.4706 0.4706 0.4706)', fillOpacity: 1 }}
                    />
                    <g filter="url(#filter0_d_3223_92782)">
                        <path
                            d="M14.4666 13.8802L11.3759 15.3683C11.0182 15.5406 10.5907 15.4679 10.3099 15.1872L0.192185 5.9622C-0.0799555 5.71407 -0.0796426 5.28561 0.19286 5.03789L1.01931 4.28657C1.24209 4.08404 1.5776 4.06913 1.81747 4.25109L14.0015 13.4942C14.4103 13.8043 14.9974 13.5127 14.9974 12.9997V13.0356C14.9974 13.3957 14.7911 13.724 14.4666 13.8802Z"
                            fill="#929292"
                            style={{
                                fill: 'color(display-p3 0.5725 0.5725 0.5725)',
                                fillOpacity: 1,
                            }}
                        />
                    </g>
                    <g filter="url(#filter1_d_3223_92782)">
                        <path
                            d="M11.3787 15.3684C11.0208 15.5405 10.5933 15.4677 10.3125 15.1869C10.6585 15.5329 11.25 15.2878 11.25 14.7986V1.20024C11.25 0.710982 10.6585 0.465957 10.3125 0.811917C10.5933 0.531134 11.0208 0.458373 11.3787 0.630468L14.4688 2.11653C14.7935 2.27268 15 2.6011 15 2.9614V13.0375C15 13.3978 14.7935 13.7262 14.4688 13.8824L11.3787 15.3684Z"
                            fill="#C7C7C7"
                            style={{
                                fill: 'color(display-p3 0.7804 0.7804 0.7804)',
                                fillOpacity: 1,
                            }}
                        />
                    </g>
                    <g style={{ mixBlendMode: 'overlay' }} opacity="0.25">
                        <path
                            fillRule="evenodd"
                            clipRule="evenodd"
                            d="M10.6251 15.397C10.8613 15.489 11.1307 15.4831 11.3692 15.3684L14.4574 13.8824C14.7819 13.7262 14.9883 13.3978 14.9883 13.0375V2.96141C14.9883 2.60109 14.7819 2.27267 14.4574 2.11652L11.3692 0.630468C11.0562 0.479886 10.69 0.516769 10.4153 0.716446C10.3761 0.744972 10.3387 0.77682 10.3036 0.811917L4.39154 6.20562L1.81636 4.25085C1.57664 4.06887 1.24133 4.0838 1.01868 4.28631L0.192736 5.03763C-0.0796016 5.28537 -0.0799137 5.71382 0.192061 5.96195L2.42534 7.99941L0.192061 10.0369C-0.0799137 10.285 -0.0796016 10.7135 0.192736 10.9612L1.01868 11.7125C1.24133 11.915 1.57664 11.93 1.81636 11.748L4.39154 9.7932L10.3036 15.1869C10.3972 15.2805 10.507 15.351 10.6251 15.397ZM11.2406 4.59425L6.75464 7.99941L11.2406 11.4046V4.59425Z"
                            fill="url(#paint0_linear_3223_92782)"
                        />
                    </g>
                </g>
            </g>
            <defs>
                <filter
                    id="filter0_d_3223_92782"
                    x="-1.26172"
                    y="2.87402"
                    width="17.5078"
                    height="13.8369"
                    filterUnits="userSpaceOnUse"
                    colorInterpolationFilters="sRGB"
                >
                    <feFlood floodOpacity="0" result="BackgroundImageFix" />
                    <feColorMatrix
                        in="SourceAlpha"
                        type="matrix"
                        values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 127 0"
                        result="hardAlpha"
                    />
                    <feOffset />
                    <feGaussianBlur stdDeviation="0.625" />
                    <feColorMatrix
                        type="matrix"
                        values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0.25 0"
                    />
                    <feBlend
                        mode="overlay"
                        in2="BackgroundImageFix"
                        result="effect1_dropShadow_3223_92782"
                    />
                    <feBlend
                        mode="normal"
                        in="SourceGraphic"
                        in2="effect1_dropShadow_3223_92782"
                        result="shape"
                    />
                </filter>
                <filter
                    id="filter1_d_3223_92782"
                    x="9.0625"
                    y="-0.711915"
                    width="7.1875"
                    height="17.4229"
                    filterUnits="userSpaceOnUse"
                    colorInterpolationFilters="sRGB"
                >
                    <feFlood floodOpacity="0" result="BackgroundImageFix" />
                    <feColorMatrix
                        in="SourceAlpha"
                        type="matrix"
                        values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 127 0"
                        result="hardAlpha"
                    />
                    <feOffset />
                    <feGaussianBlur stdDeviation="0.625" />
                    <feColorMatrix
                        type="matrix"
                        values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0.25 0"
                    />
                    <feBlend
                        mode="overlay"
                        in2="BackgroundImageFix"
                        result="effect1_dropShadow_3223_92782"
                    />
                    <feBlend
                        mode="normal"
                        in="SourceGraphic"
                        in2="effect1_dropShadow_3223_92782"
                        result="shape"
                    />
                </filter>
                <linearGradient
                    id="paint0_linear_3223_92782"
                    x1="7.48828"
                    y1="0.538086"
                    x2="7.48828"
                    y2="15.4608"
                    gradientUnits="userSpaceOnUse"
                >
                    <stop stopColor="white" style={{ stopColor: 'white', stopOpacity: 1 }} />
                    <stop
                        offset="1"
                        stopColor="white"
                        stopOpacity="0"
                        style={{ stopColor: 'none', stopOpacity: 0 }}
                    />
                </linearGradient>
                <clipPath id="clip0_3223_92782">
                    <rect
                        width="15"
                        height="15"
                        fill="white"
                        style={{ fill: 'white', fillOpacity: 1 }}
                        transform="translate(0 0.5)"
                    />
                </clipPath>
            </defs>
        </svg>
    ),
    CursorLogo: ({ className, ...props }: IconProps) => (
        <svg
            width="16"
            height="16"
            viewBox="0 0 16 16"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path d="M0 4.5375L7.56101 0.199219V4.5375H0Z" fill="url(#paint0_linear_3223_92799)" />
            <path
                d="M0 13.3378L7.49903 8.9375V13.3378V17.738L0 13.3378Z"
                fill="url(#paint1_linear_3223_92799)"
            />
            <path
                d="M15 13.3378L7.50097 8.9375V13.3378V17.738L15 13.3378Z"
                fill="url(#paint2_linear_3223_92799)"
            />
            <path
                d="M7.5 8.93737L14.999 4.53711V8.93737V13.3376L7.5 8.93737Z"
                fill="url(#paint3_linear_3223_92799)"
            />
            <path
                d="M7.5 8.93737L0.000967979 4.53711V8.93737V13.3376L7.5 8.93737Z"
                fill="url(#paint4_linear_3223_92799)"
            />
            <path
                d="M15 4.5375L7.56294 0.199219V4.5375H15Z"
                fill="url(#paint5_linear_3223_92799)"
            />
            <path d="M0 4.53724L7.49903 8.9375L14.9981 4.53724H0Z" fill="white" />
            <path d="M7.5 8.93829V17.8008L14.999 4.53803L7.5 8.93829Z" fill="#E4E4E4" />
            <defs>
                <linearGradient
                    id="paint0_linear_3223_92799"
                    x1="5.82828"
                    y1="3.40578"
                    x2="7.81095"
                    y2="4.54116"
                    gradientUnits="userSpaceOnUse"
                >
                    <stop stopColor="#9B9B9B" />
                    <stop offset="1" stopColor="#3C3C3C" />
                </linearGradient>
                <linearGradient
                    id="paint1_linear_3223_92799"
                    x1="7.49903"
                    y1="10.5857"
                    x2="7.49903"
                    y2="17.2094"
                    gradientUnits="userSpaceOnUse"
                >
                    <stop stopColor="#6F6F6F" />
                    <stop offset="0.362601" stopColor="#878787" />
                    <stop offset="0.425081" stopColor="#989898" />
                    <stop offset="1" stopColor="#AEAEAE" />
                </linearGradient>
                <linearGradient
                    id="paint2_linear_3223_92799"
                    x1="7.50097"
                    y1="10.5857"
                    x2="7.50096"
                    y2="17.2094"
                    gradientUnits="userSpaceOnUse"
                >
                    <stop stopColor="#6F6F6F" />
                    <stop offset="0.362601" stopColor="#B0B0B0" />
                    <stop offset="0.425081" stopColor="#CCCCCC" />
                    <stop offset="1" stopColor="#D9D9D9" />
                </linearGradient>
                <linearGradient
                    id="paint3_linear_3223_92799"
                    x1="14.999"
                    y1="6.18526"
                    x2="14.999"
                    y2="12.809"
                    gradientUnits="userSpaceOnUse"
                >
                    <stop stopColor="#3C3C3C" />
                    <stop offset="1" stopColor="#232323" />
                    <stop offset="1" stopColor="#AEAEAE" />
                </linearGradient>
                <linearGradient
                    id="paint4_linear_3223_92799"
                    x1="0.000968457"
                    y1="9.0934"
                    x2="6.8823"
                    y2="8.88955"
                    gradientUnits="userSpaceOnUse"
                >
                    <stop stopColor="#4D4D4D" />
                    <stop offset="1" stopColor="#383838" />
                </linearGradient>
                <linearGradient
                    id="paint5_linear_3223_92799"
                    x1="9.26727"
                    y1="3.40578"
                    x2="7.30131"
                    y2="4.51313"
                    gradientUnits="userSpaceOnUse"
                >
                    <stop stopColor="#414141" />
                    <stop offset="1" stopColor="#0A0A0A" />
                </linearGradient>
            </defs>
        </svg>
    ),

    WindsurfLogo: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width={15}
            height={15}
            viewBox="0 0 69 119"
            fill="none"
            className={className}
            {...props}
        >
            <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M0.627393 4.31968C-0.174635 2.2935 1.2378 0.0970819 3.41639 0.0482939C13.1956 -0.170706 36.8123 0.062288 49.4998 6.70279C70.4998 17.694 68.4998 52.1957 68.4998 52.1957C68.4998 52.1957 65.4998 38.4218 49.4998 31.2074C35.4998 24.8948 8.49979 24.2078 8.49979 24.2078L0.627393 4.31968ZM10.592 36.0501C10.0299 34.3331 11.1999 32.5724 13.0064 32.5468C20.0859 32.4467 36.6633 33.2471 51.4998 41.6936C71.9998 53.3644 68.6156 85.2391 68.6156 85.2391C68.6156 85.2391 64.4002 70.0333 50.5503 63.1971C38.4317 57.2154 17.7073 57.782 17.7073 57.782L10.592 36.0501ZM21.9398 65.9814C20.4243 66.0447 19.4843 67.5501 19.9955 68.9782L28.0902 91.5882C28.0902 91.5882 42.8182 90.6668 52.9979 95.6914C64.6318 101.434 67.9979 118.691 67.9979 118.691C67.9979 118.691 70.5051 85.1901 54.476 74.0739C42.9474 66.0789 28.1443 65.722 21.9398 65.9814Z"
                fill="currentColor"
            />
        </svg>
    ),

    DiscordLogo: ({ className, ...props }: IconProps) => (
        <svg
            width="24"
            height="25"
            viewBox="0 0 24 25"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M19.6361 5.79246C18.1907 5.12721 16.6648 4.65527 15.0973 4.38867C14.8828 4.77413 14.6888 5.17071 14.5159 5.57676C12.8463 5.32384 11.1484 5.32384 9.47881 5.57676C9.30587 5.17075 9.1118 4.77417 8.8974 4.38867C7.32897 4.65752 5.80205 5.13059 4.35518 5.79594C1.48276 10.0682 0.704092 14.2343 1.09342 18.3412C2.77558 19.5906 4.6584 20.5409 6.66003 21.1505C7.11074 20.5412 7.50956 19.8947 7.85226 19.2179C7.20135 18.9736 6.57311 18.672 5.9748 18.3169C6.13227 18.2021 6.28627 18.0838 6.43508 17.969C8.17601 18.792 10.0761 19.2187 12 19.2187C13.9238 19.2187 15.8239 18.792 17.5648 17.969C17.7154 18.0925 17.8694 18.2108 18.0251 18.3169C17.4257 18.6726 16.7963 18.9747 16.1442 19.2197C16.4865 19.8961 16.8853 20.542 17.3364 21.1505C19.3398 20.5433 21.224 19.5935 22.9065 18.343C23.3633 13.5802 22.1261 9.45238 19.6361 5.79246ZM8.34541 15.8155C7.26047 15.8155 6.36414 14.8257 6.36414 13.608C6.36414 12.3904 7.22932 11.3919 8.34195 11.3919C9.45458 11.3919 10.344 12.3904 10.325 13.608C10.3059 14.8257 9.45112 15.8155 8.34541 15.8155ZM15.6545 15.8155C14.5678 15.8155 13.675 14.8257 13.675 13.608C13.675 12.3904 14.5401 11.3919 15.6545 11.3919C16.7689 11.3919 17.6514 12.3904 17.6323 13.608C17.6133 14.8257 16.7602 15.8155 15.6545 15.8155Z"
                fill="currentColor"
            />
        </svg>
    ),

    SocialLinkedIn: ({ className, ...props }: IconProps) => (
        <svg
            width="24"
            height="25"
            viewBox="0 0 24 25"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M19.65 3.76953H4.35C3.99196 3.76953 3.64858 3.91176 3.39541 4.16494C3.14223 4.41811 3 4.76149 3 5.11953V20.4195C3 20.7775 3.14223 21.1209 3.39541 21.3741C3.64858 21.6273 3.99196 21.7695 4.35 21.7695H19.65C20.008 21.7695 20.3514 21.6273 20.6046 21.3741C20.8578 21.1209 21 20.7775 21 20.4195V5.11953C21 4.76149 20.8578 4.41811 20.6046 4.16494C20.3514 3.91176 20.008 3.76953 19.65 3.76953ZM8.4 19.0695H5.7V10.9695H8.4V19.0695ZM7.05 9.39453C6.74056 9.38569 6.4406 9.28585 6.18758 9.1075C5.93456 8.92915 5.7397 8.68019 5.62737 8.39173C5.51503 8.10327 5.49019 7.7881 5.55595 7.4856C5.6217 7.18311 5.77515 6.90669 5.9971 6.69091C6.21906 6.47512 6.49968 6.32952 6.80391 6.27231C7.10814 6.21509 7.42248 6.2488 7.70766 6.36922C7.99284 6.48963 8.23622 6.69142 8.40737 6.94936C8.57853 7.20731 8.66987 7.50997 8.67 7.81953C8.66289 8.24284 8.4885 8.64613 8.18495 8.94126C7.88139 9.23638 7.47335 9.39935 7.05 9.39453ZM18.3 19.0695H15.6V14.8035C15.6 13.5255 15.06 13.0665 14.358 13.0665C14.1522 13.0802 13.9511 13.1344 13.7663 13.2261C13.5815 13.3177 13.4166 13.445 13.2811 13.6005C13.1457 13.7561 13.0422 13.9369 12.9768 14.1325C12.9114 14.3281 12.8853 14.5347 12.9 14.7405C12.8955 14.7824 12.8955 14.8246 12.9 14.8665V19.0695H10.2V10.9695H12.81V12.1395C13.0733 11.739 13.435 11.4128 13.8605 11.1922C14.286 10.9716 14.761 10.8639 15.24 10.8795C16.635 10.8795 18.264 11.6535 18.264 14.1735L18.3 19.0695Z"
                fill="currentColor"
            />
        </svg>
    ),
    SocialSubstack: ({ className, ...props }: IconProps) => (
        <svg
            width="24"
            height="25"
            viewBox="0 0 24 25"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M4.33398 4.41992H19.6673V6.56876H4.33398V4.41992ZM4.33398 12.258H19.6673V21.9199L11.9991 17.6204L4.33398 21.9199V12.258ZM4.33398 8.33895H19.6673V10.4878H4.33398V8.33895Z"
                fill="currentColor"
            />
        </svg>
    ),
    SocialYoutube: ({ className, ...props }: IconProps) => (
        <svg
            width="24"
            height="25"
            viewBox="0 0 24 25"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M20.2043 4.77729C21.1084 5.05716 21.8189 5.87878 22.0609 6.92428C22.4982 8.81739 22.5 12.7695 22.5 12.7695C22.5 12.7695 22.5 16.7217 22.0609 18.6148C21.8189 19.6603 21.1084 20.4819 20.2043 20.7617C18.5673 21.2695 12 21.2695 12 21.2695C12 21.2695 5.43274 21.2695 3.79568 20.7617C2.89159 20.4819 2.1811 19.6603 1.93908 18.6148C1.5 16.7217 1.5 12.7695 1.5 12.7695C1.5 12.7695 1.5 8.81739 1.93908 6.92428C2.1811 5.87878 2.89159 5.05716 3.79568 4.77729C5.43274 4.26953 12 4.26953 12 4.26953C12 4.26953 18.5673 4.26953 20.2043 4.77729ZM15.5134 12.7698L9.79785 16.0694V9.47018L15.5134 12.7698Z"
                fill="currentColor"
            />
        </svg>
    ),

    SocialX: ({ className, ...props }: IconProps) => (
        <svg
            width="24"
            height="26"
            viewBox="0 0 24 26"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M13.6566 11.4013L20.1406 3.86426H18.6041L12.9741 10.4086L8.47741 3.86426H3.29102L10.0909 13.7605L3.29102 21.6643H4.82759L10.773 14.7532L15.5219 21.6643H20.7083L13.6563 11.4013H13.6566ZM11.5521 13.8477L10.8631 12.8622L5.38125 5.02097H7.74134L12.1653 11.3491L12.8542 12.3345L18.6048 20.5601H16.2448L11.5521 13.848V13.8477Z"
                fill="currentColor"
            />
        </svg>
    ),

    Component: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M5.59712 3.15074L7.05696 1.69087C7.30109 1.44679 7.69677 1.44679 7.9409 1.69087L9.40071 3.15074C9.64484 3.39482 9.64484 3.79054 9.40071 4.03462L7.9409 5.49449C7.69677 5.73857 7.30109 5.73857 7.05696 5.49449L5.59712 4.03462C5.35304 3.79054 5.35304 3.39482 5.59712 3.15074Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinejoin="round"
            />
            <path
                d="M5.59712 10.9632L7.05696 9.50341C7.30109 9.25928 7.69677 9.25928 7.9409 9.50341L9.40071 10.9632C9.64484 11.2073 9.64484 11.603 9.40071 11.8472L7.9409 13.307C7.69677 13.5511 7.30109 13.5511 7.05696 13.307L5.59712 11.8472C5.35304 11.603 5.35304 11.2073 5.59712 10.9632Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinejoin="round"
            />
            <path
                d="M1.69087 7.05696L3.15074 5.59712C3.39482 5.35304 3.79054 5.35304 4.03462 5.59712L5.49449 7.05696C5.73857 7.30109 5.73857 7.69677 5.49449 7.9409L4.03462 9.40071C3.79054 9.64484 3.39482 9.64484 3.15074 9.40071L1.69087 7.9409C1.44679 7.69677 1.44679 7.30109 1.69087 7.05696Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinejoin="round"
            />
            <path
                d="M9.50341 7.05696L10.9632 5.59712C11.2073 5.35304 11.603 5.35304 11.8472 5.59712L13.307 7.05696C13.5511 7.30109 13.5511 7.69677 13.307 7.9409L11.8472 9.40071C11.603 9.64484 11.2073 9.64484 10.9632 9.40071L9.50341 7.9409C9.25928 7.69677 9.25928 7.30109 9.50341 7.05696Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinejoin="round"
            />
        </svg>
    ),
    Directory: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width={15}
            height={15}
            viewBox="0 0 15 15"
            fill="none"
            className={className}
            {...props}
        >
            <path
                d="M2 11.5C2 11.7761 2.22386 12 2.5 12H12.5C12.7761 12 13 11.7761 13 11.5V5C13 4.72386 12.7761 4.5 12.5 4.5H9.5H7.83333C7.50878 4.5 7.19298 4.39473 6.93333 4.2L5.33333 3H2.5C2.22386 3 2 3.22386 2 3.5L2 6.5L2 11.5ZM2.5 13C1.67157 13 1 12.3284 1 11.5L1 6.5L1 3.5C1 2.67157 1.67157 2 2.5 2H5.41667C5.57894 2 5.73684 2.05263 5.86667 2.15L7.53333 3.4C7.61988 3.46491 7.72515 3.5 7.83333 3.5H9.5H12.5C13.3284 3.5 14 4.17157 14 5V11.5C14 12.3284 13.3284 13 12.5 13H2.5Z"
                fill="currentColor"
                fillRule="evenodd"
                clipRule="evenodd"
            />
        </svg>
    ),
    DirectoryOpen: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width={15}
            height={15}
            viewBox="0 0 15 15"
            fill="none"
            className={className}
            {...props}
        >
            <path
                d="M2.13713 11.844C2.22824 11.9401 2.35712 12 2.5 12H11.6916C11.9274 12 12.1311 11.8353 12.1805 11.6048L13.2519 6.60477C13.3186 6.29351 13.0813 6 12.763 6H12.5L3.80842 6C3.57265 6 3.36892 6.1647 3.31951 6.39524L3.1139 7.35476L2.7389 9.10476L2.3639 10.8548L2.1764 11.7298C2.16774 11.7702 2.15442 11.8084 2.13713 11.844ZM2 7.78036L2.1361 7.14524L2.34171 6.18571C2.48991 5.4941 3.10111 5 3.80842 5L12 5C12 4.72386 11.7761 4.5 11.5 4.5H9.5H7.83333C7.50878 4.5 7.19298 4.39473 6.93333 4.2L5.33333 3H2.5C2.22386 3 2 3.22386 2 3.5L2 6.5L2 7.78036ZM13 5.01844V5C13 4.17157 12.3284 3.5 11.5 3.5H9.5H7.83333C7.72515 3.5 7.61988 3.46491 7.53333 3.4L5.86667 2.15C5.73684 2.05263 5.57894 2 5.41667 2H2.5C1.67157 2 1 2.67157 1 3.5L1 6.5L1 11.5C1 12.3284 1.67157 13 2.5 13H11.6916C12.3989 13 13.0101 12.5059 13.1583 11.8143L14.2297 6.81429C14.4129 5.95961 13.832 5.14952 13 5.01844Z"
                fill="currentColor"
                fillRule="evenodd"
                clipRule="evenodd"
            />
        </svg>
    ),
    DirectManipulation: ({ className, ...props }: IconProps) => (
        <svg
            width={15}
            height={15}
            viewBox="0 0 15 15"
            fill="none"
            className={className}
            {...props}
            xmlns="http://www.w3.org/2000/svg"
        >
            <path
                d="M10.5 4V4.83333C10.5 5.20152 10.7985 5.5 11.1667 5.5H12M10.5 4V3.16667C10.5 2.79848 10.7985 2.5 11.1667 2.5H12.8333C13.2015 2.5 13.5 2.79848 13.5 3.16667V4.83333C13.5 5.20152 13.2015 5.5 12.8333 5.5H12M10.5 4H5.5M12 5.5V6.83333M4 5.5V10.5M5.33333 12V11.1667C5.33333 10.7985 5.03485 10.5 4.66667 10.5H3.16667C2.79848 10.5 2.5 10.7985 2.5 11.1667V12.8333C2.5 13.2015 2.79848 13.5 3.16667 13.5H4.66667C5.03485 13.5 5.33333 13.2015 5.33333 12.8333V12ZM5.33333 12H6.83333M3.16667 5.5H4.83333C5.20152 5.5 5.5 5.20152 5.5 4.83333V3.16667C5.5 2.79848 5.20152 2.5 4.83333 2.5H3.16667C2.79848 2.5 2.5 2.79848 2.5 3.16667V4.83333C2.5 5.20152 2.79848 5.5 3.16667 5.5ZM8.61087 8.17453L13.1652 9.4758C13.4697 9.5628 13.5144 9.97573 13.2356 10.1259L11.3075 11.1641C11.2467 11.1968 11.1968 11.2467 11.1641 11.3075L10.1259 13.2356C9.97573 13.5144 9.5628 13.4697 9.4758 13.1652L8.17453 8.61087C8.09847 8.3446 8.3446 8.09847 8.61087 8.17453Z"
                stroke="currentColor"
                fill="stroke:currentColor; stroke-opacity:1;"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),

    EyeDropper: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width={15}
            height={15}
            fill="none"
            className={className}
            {...props}
        >
            <path
                fill="currentColor"
                fillRule="evenodd"
                clipRule="evenodd"
                d="M9.65098 3.01801C10.3799 2.26432 11.585 2.25428 12.3263 2.99571C13.0677 3.73715 13.0577 4.94231 12.304 5.67128L10.1041 7.79928C10.0222 7.8785 9.97552 7.98729 9.97457 8.10124C9.97362 8.21519 10.0185 8.32474 10.099 8.40531L10.6259 8.93224C10.7694 9.0757 10.7877 9.26188 10.7148 9.39002C10.5901 9.60936 10.452 9.80888 10.3287 9.92046C10.3126 9.93507 10.2989 9.94616 10.2876 9.95455C9.49985 9.34257 8.75216 8.59581 7.7444 7.58796C6.74234 6.58582 6.09783 5.92672 5.3679 5.03152C5.37539 5.02186 5.38474 5.01062 5.39637 4.9978C5.50841 4.87426 5.70999 4.73496 5.93151 4.60884C6.06074 4.53526 6.24789 4.55385 6.39152 4.6975L6.91718 5.2232C6.99774 5.30377 7.10729 5.34862 7.22122 5.34767C7.33516 5.34672 7.44394 5.30005 7.52316 5.21815L9.65098 3.01801ZM12.9273 2.39465C11.8501 1.31734 10.0992 1.33193 9.04003 2.42704L7.21263 4.31655L6.99254 4.09643C6.61768 3.72155 6.019 3.5809 5.511 3.87012C5.27335 4.00543 4.97343 4.19889 4.76679 4.42673C4.66384 4.54024 4.55311 4.69549 4.51041 4.88697C4.46226 5.10293 4.51054 5.32376 4.6602 5.50846C5.12817 6.086 5.55941 6.56637 6.05118 7.07991L2.04643 11.0827C1.4409 11.6879 1.44076 12.6695 2.04611 13.2749C2.65134 13.8802 3.6326 13.8802 4.23782 13.2749L8.23887 9.27353C8.78734 9.80411 9.29355 10.2634 9.82262 10.6694C10.01 10.8132 10.2294 10.8558 10.4415 10.8069C10.6311 10.7631 10.7853 10.6537 10.8991 10.5507C11.1269 10.3445 11.3192 10.0466 11.4536 9.81026C11.7424 9.30248 11.6007 8.70501 11.2269 8.33118L11.0056 8.10983L12.895 6.28228C13.99 5.22307 14.0046 3.47196 12.9273 2.39465ZM2.64727 11.6839C2.37384 11.9572 2.37378 12.4005 2.64713 12.6738C2.92042 12.9472 3.36352 12.9472 3.63681 12.6738L7.63192 8.6784L6.64339 7.68979L2.64727 11.6839Z"
            />
        </svg>
    ),
    Return: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width={15}
            height={15}
            fill="none"
            className={className}
            {...props}
        >
            <path
                fill="currentColor"
                fillRule="evenodd"
                clipRule="evenodd"
                d="M5.3312 11.3579C5.52669 11.1628 5.52705 10.8462 5.33201 10.6508L4.08798 9.40391H8.38281H12.4828C13.5322 9.40391 14.3828 8.55325 14.3828 7.50391V5.50391C14.3828 4.39934 13.4874 3.50391 12.3828 3.50391H8.88281C8.60667 3.50391 8.38281 3.72776 8.38281 4.00391C8.38281 4.28005 8.60667 4.50391 8.88281 4.50391H12.3828C12.9351 4.50391 13.3828 4.95162 13.3828 5.50391V7.50391C13.3828 8.00096 12.9799 8.40391 12.4828 8.40391H8.38281H4.08798L5.33201 7.15706C5.52705 6.96157 5.52669 6.64499 5.3312 6.44995C5.13572 6.25491 4.81914 6.25527 4.6241 6.45075L2.52886 8.55075C2.33413 8.74592 2.33413 9.06189 2.52886 9.25706L4.6241 11.3571C4.81914 11.5525 5.13572 11.5529 5.3312 11.3579Z"
            />
        </svg>
    ),
    Tablet: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width={15}
            height={15}
            fill="none"
            className={className}
            {...props}
        >
            <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M2.89885 1.78968C2.89885 1.57167 3.07558 1.39494 3.29359 1.39494H11.7146C11.9326 1.39494 12.1094 1.57167 12.1094 1.78968V13.2107C12.1094 13.4287 11.9326 13.6055 11.7146 13.6055H3.29359C3.07558 13.6055 2.89885 13.4287 2.89885 13.2107V1.78968ZM3.29359 0.605469C2.63956 0.605469 2.10938 1.13566 2.10938 1.78968V13.2107C2.10938 13.8648 2.63956 14.3949 3.29359 14.3949H11.7146C12.3687 14.3949 12.8988 13.8648 12.8988 13.2107V1.78968C12.8988 1.13566 12.3687 0.605469 11.7146 0.605469H3.29359ZM6.00041 12.2241C5.84781 12.2241 5.7241 12.3478 5.7241 12.5004C5.7241 12.653 5.84781 12.7767 6.00041 12.7767H9.00041C9.15302 12.7767 9.27673 12.653 9.27673 12.5004C9.27673 12.3478 9.15302 12.2241 9.00041 12.2241H6.00041Z"
                fill="currentColor"
            />
        </svg>
    ),
    Terminal: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <rect
                x="1.47"
                y="1.97"
                width="12.06"
                height="11.06"
                rx="1.03"
                stroke="currentColor"
                strokeWidth="0.94"
            />
            <path
                d="M4 9.5L6 7.5L4 5.5"
                stroke="currentColor"
                strokeWidth="0.84"
                strokeLinecap="round"
            />
            <path
                d="M7.5 9.5L10.9989 9.49303"
                stroke="currentColor"
                strokeWidth="0.9"
                strokeLinecap="round"
            />
        </svg>
    ),
    H1: ({ className, ...props }: IconProps) => (
        <H1Icon
            className={className}
            letterClassName={cn('letter', {
                'fill-foreground/50 dark:fill-foreground/50': !className?.includes(
                    'fill-white dark:fill-primary',
                ),
            })}
            levelClassName={cn('level', {
                'fill-foreground dark:fill-foreground': !className?.includes(
                    'fill-white dark:fill-primary',
                ),
            })}
            {...props}
        />
    ),
    H2: ({ className, ...props }: IconProps) => (
        <H2Icon
            className={className}
            letterClassName={cn('letter', {
                'fill-foreground/50 dark:fill-foreground/50': !className?.includes(
                    'fill-white dark:fill-primary',
                ),
            })}
            levelClassName={cn('level', {
                'fill-foreground dark:fill-foreground': !className?.includes(
                    'fill-white dark:fill-primary',
                ),
            })}
            {...props}
        />
    ),
    H3: ({ className, ...props }: IconProps) => (
        <H3Icon
            className={className}
            letterClassName={cn('letter', {
                'fill-foreground/50 dark:fill-foreground/50': !className?.includes(
                    'fill-white dark:fill-primary',
                ),
            })}
            levelClassName={cn('level', {
                'fill-foreground dark:fill-foreground': !className?.includes(
                    'fill-white dark:fill-primary',
                ),
            })}
            {...props}
        />
    ),
    H4: ({ className, ...props }: IconProps) => (
        <H4Icon
            className={className}
            letterClassName={cn(
                {
                    'fill-foreground/50 dark:fill-foreground/50': !className?.includes(
                        'fill-white dark:fill-primary',
                    ),
                },
                className,
            )}
            levelClassName={cn(
                {
                    'stroke-[#313131] dark:stroke-[#CECECE] fill-none': !className?.includes(
                        'fill-white dark:fill-primary',
                    ),
                },
                {
                    'stroke-white dark:stroke-primary fill-none': className?.includes(
                        'fill-white dark:fill-primary',
                    ),
                },
            )}
            {...props}
        />
    ),
    H5: ({ className, ...props }: IconProps) => (
        <H5Icon
            className={className}
            letterClassName={cn(
                {
                    'fill-foreground/50 dark:fill-foreground/50': !className?.includes(
                        'fill-white dark:fill-primary',
                    ),
                },
                className,
            )}
            levelClassName={cn(
                {
                    'stroke-[#313131] dark:stroke-[#CECECE] fill-none': !className?.includes(
                        'fill-white dark:fill-primary',
                    ),
                },
                {
                    'stroke-white dark:stroke-primary fill-none': className?.includes(
                        'fill-white dark:fill-primary',
                    ),
                },
            )}
            {...props}
        />
    ),
    H6: ({ className, ...props }: IconProps) => (
        <H6Icon
            className={className}
            letterClassName={cn(
                {
                    'fill-foreground/50 dark:fill-foreground/50': !className?.includes(
                        'fill-white dark:fill-primary',
                    ),
                },
                className,
            )}
            levelClassName={cn(
                {
                    'fill-[#313131] dark:fill-[#CECECE]': !className?.includes(
                        'fill-white dark:fill-primary',
                    ),
                },
                className,
            )}
            {...props}
        />
    ),
    Landscape: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width="24"
            height="24"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            strokeWidth="2"
            strokeLinecap="round"
            strokeLinejoin="round"
            className={className}
            {...props}
        >
            <rect width="20" height="12" x="2" y="6" rx="2" />
        </svg>
    ),
    Layers: ({ className, ...props }: IconProps) => (
        <svg
            width="16"
            height="16"
            viewBox="0 0 16 16"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M8.05648 3.36597C8.02029 3.35197 7.9801 3.35197 7.94385 3.36597L2.80306 5.35219C2.66981 5.40368 2.66981 5.59221 2.80306 5.64369L7.94385 7.62993C7.9801 7.64393 8.02029 7.64393 8.05648 7.62993L13.1973 5.64369C13.3305 5.59221 13.3305 5.40368 13.1973 5.35219L8.05648 3.36597ZM7.60597 2.49147C7.85966 2.39347 8.14072 2.39347 8.39435 2.49147L13.5352 4.4777C14.4679 4.83807 14.4679 6.15781 13.5352 6.51819L8.39435 8.50443C8.14072 8.60243 7.85966 8.60243 7.60597 8.50443L2.46519 6.51819C1.53244 6.15781 1.53244 4.83808 2.46519 4.4777L7.60597 2.49147Z"
                fill="currentColor"
            />
            <path
                d="M13.5352 9.02203L8.39435 11.0083C8.14072 11.1063 7.85966 11.1063 7.60597 11.0083L2.46519 9.02203C1.90934 8.80728 1.68473 8.25184 1.79137 7.76172L7.91747 10.1287C7.94091 10.1377 7.96541 10.1428 7.9901 10.144C7.99572 10.1443 8.00141 10.1443 8.00704 10.1441C8.03329 10.1434 8.05947 10.1383 8.08441 10.1287L14.2091 7.76228C14.3155 8.25222 14.0909 8.80734 13.5352 9.02203Z"
                fill="currentColor"
            />
            <path
                d="M13.5352 11.522L8.39436 13.5082C8.14073 13.6062 7.85967 13.6062 7.60598 13.5082L2.46519 11.522C1.90934 11.3072 1.68473 10.7518 1.79137 10.2617L7.91748 12.6286C7.94092 12.6377 7.96542 12.6428 7.99011 12.6439C7.99573 12.6443 8.00142 12.6443 8.00704 12.6441C8.03329 12.6434 8.05948 12.6382 8.08442 12.6286L14.2091 10.2622C14.3155 10.7522 14.0909 11.3073 13.5352 11.522Z"
                fill="currentColor"
            />
        </svg>
    ),
    Opacity: ({ className, ...props }: IconProps) => (
        <svg
            width="18"
            height="18"
            viewBox="0 0 18 18"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M14.625 5.2125V12.7875H15.75V5.2125H14.625ZM12.7875 14.625H5.2125V15.75H12.7875V14.625ZM3.375 12.7875V5.2125H2.25V12.7875H3.375ZM5.2125 3.375H12.7875V2.25H5.2125V3.375ZM5.2125 14.625C4.78318 14.625 4.49502 14.6246 4.27311 14.6064C4.05776 14.5889 3.9548 14.5574 3.88688 14.5229L3.37615 15.5252C3.62909 15.6541 3.89659 15.7044 4.1815 15.7277C4.45985 15.7505 4.80174 15.75 5.2125 15.75V14.625ZM2.25 12.7875C2.25 13.1983 2.24957 13.5401 2.27231 13.8185C2.29559 14.1035 2.34592 14.3709 2.4748 14.6239L3.47718 14.1131C3.44258 14.0452 3.41117 13.9422 3.39357 13.7269C3.37544 13.505 3.375 13.2168 3.375 12.7875H2.25ZM3.88688 14.5229C3.71048 14.4329 3.56706 14.2895 3.47718 14.1131L2.4748 14.6239C2.67254 15.0119 2.98806 15.3275 3.37615 15.5252L3.88688 14.5229ZM14.625 12.7875C14.625 13.2168 14.6246 13.505 14.6064 13.7269C14.5889 13.9422 14.5574 14.0452 14.5229 14.1131L15.5252 14.6239C15.6541 14.3709 15.7044 14.1035 15.7277 13.8185C15.7505 13.5401 15.75 13.1983 15.75 12.7875H14.625ZM12.7875 15.75C13.1983 15.75 13.5401 15.7505 13.8185 15.7277C14.1035 15.7044 14.3709 15.6541 14.6239 15.5252L14.1131 14.5229C14.0452 14.5574 13.9422 14.5889 13.7269 14.6064C13.505 14.6246 13.2168 14.625 12.7875 14.625V15.75ZM14.5229 14.1131C14.4329 14.2895 14.2895 14.4329 14.1131 14.5229L14.6239 15.5252C15.0119 15.3275 15.3275 15.0119 15.5252 14.6239L14.5229 14.1131ZM15.75 5.2125C15.75 4.80174 15.7505 4.45985 15.7277 4.1815C15.7044 3.89659 15.6541 3.62909 15.5252 3.37615L14.5229 3.88688C14.5574 3.9548 14.5889 4.05776 14.6064 4.27311C14.6246 4.49502 14.625 4.78318 14.625 5.2125H15.75ZM12.7875 3.375C13.2168 3.375 13.505 3.37544 13.7269 3.39357C13.9422 3.41117 14.0452 3.44258 14.1131 3.47718L14.6239 2.4748C14.3709 2.34592 14.1035 2.29559 13.8185 2.27231C13.5401 2.24957 13.1983 2.25 12.7875 2.25V3.375ZM15.5252 3.37615C15.3275 2.98806 15.0119 2.67254 14.6239 2.4748L14.1131 3.47718C14.2895 3.56706 14.4329 3.71048 14.5229 3.88688L15.5252 3.37615ZM3.375 5.2125C3.375 4.78318 3.37544 4.49502 3.39357 4.27311C3.41117 4.05776 3.44258 3.9548 3.47718 3.88688L2.4748 3.37615C2.34592 3.62909 2.29559 3.89659 2.27231 4.1815C2.24957 4.45985 2.25 4.80174 2.25 5.2125H3.375ZM5.2125 2.25C4.80174 2.25 4.45985 2.24957 4.1815 2.27231C3.89659 2.29559 3.62909 2.34592 3.37615 2.4748L3.88688 3.47718C3.9548 3.44258 4.05776 3.41117 4.27311 3.39357C4.49502 3.37544 4.78318 3.375 5.2125 3.375V2.25ZM3.47718 3.88688C3.56706 3.71048 3.71048 3.56706 3.88688 3.47718L3.37615 2.4748C2.98806 2.67254 2.67254 2.98806 2.4748 3.37615L3.47718 3.88688Z"
                fill="currentColor"
            />
            <path
                d="M6.6748 12C7.04753 12 7.3495 12.3021 7.34961 12.6748C7.34961 13.0476 7.0476 13.3496 6.6748 13.3496C6.3021 13.3495 6 13.0475 6 12.6748C6.00011 12.3022 6.30217 12.0001 6.6748 12ZM8.6748 12C9.04753 12 9.3495 12.3021 9.34961 12.6748C9.34961 13.0476 9.0476 13.3496 8.6748 13.3496C8.3021 13.3495 8 13.0475 8 12.6748C8.00011 12.3022 8.30217 12.0001 8.6748 12ZM10.6748 12C11.0475 12 11.3495 12.3021 11.3496 12.6748C11.3496 13.0476 11.0476 13.3496 10.6748 13.3496C10.3021 13.3495 10 13.0475 10 12.6748C10.0001 12.3022 10.3022 12.0001 10.6748 12ZM12.6748 12C13.0475 12 13.3495 12.3021 13.3496 12.6748C13.3496 13.0476 13.0476 13.3496 12.6748 13.3496C12.3021 13.3495 12 13.0475 12 12.6748C12.0001 12.3022 12.3022 12.0001 12.6748 12ZM8.6748 10C9.04753 10 9.3495 10.3021 9.34961 10.6748C9.34961 11.0476 9.0476 11.3496 8.6748 11.3496C8.3021 11.3495 8 11.0475 8 10.6748C8.00011 10.3022 8.30217 10.0001 8.6748 10ZM10.6748 10C11.0475 10 11.3495 10.3021 11.3496 10.6748C11.3496 11.0476 11.0476 11.3496 10.6748 11.3496C10.3021 11.3495 10 11.0475 10 10.6748C10.0001 10.3022 10.3022 10.0001 10.6748 10ZM12.6748 10C13.0475 10 13.3495 10.3021 13.3496 10.6748C13.3496 11.0476 13.0476 11.3496 12.6748 11.3496C12.3021 11.3495 12 11.0475 12 10.6748C12.0001 10.3022 12.3022 10.0001 12.6748 10ZM10.6748 8C11.0475 8 11.3495 8.3021 11.3496 8.6748C11.3496 9.0476 11.0476 9.34961 10.6748 9.34961C10.3021 9.3495 10 9.04753 10 8.6748C10.0001 8.30217 10.3022 8.00011 10.6748 8ZM12.6748 8C13.0475 8 13.3495 8.3021 13.3496 8.6748C13.3496 9.0476 13.0476 9.34961 12.6748 9.34961C12.3021 9.3495 12 9.04753 12 8.6748C12.0001 8.30217 12.3022 8.00011 12.6748 8ZM12.6748 6C13.0475 6 13.3495 6.3021 13.3496 6.6748C13.3496 7.0476 13.0476 7.34961 12.6748 7.34961C12.3021 7.3495 12 7.04753 12 6.6748C12.0001 6.30217 12.3022 6.00011 12.6748 6Z"
                fill="currentColor"
            />
        </svg>
    ),
    Play: ({ className, ...props }: IconProps) => (
        <svg
            width="24"
            height="24"
            viewBox="0 0 24 24"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M12.25 3.75C7.55558 3.75 3.75 7.55558 3.75 12.25C3.75 16.9444 7.55558 20.75 12.25 20.75C16.9444 20.75 20.75 16.9444 20.75 12.25C20.75 7.55558 16.9444 3.75 12.25 3.75ZM2.25 12.25C2.25 6.72715 6.72715 2.25 12.25 2.25C17.7728 2.25 22.25 6.72715 22.25 12.25C22.25 17.7728 17.7728 22.25 12.25 22.25C6.72715 22.25 2.25 17.7728 2.25 12.25Z"
                fill="currentColor"
            />
            <path
                d="M10.25 15.054V9.44617C10.25 9.04446 10.6998 8.80676 11.0317 9.03305L15.1441 11.837C15.4352 12.0355 15.4352 12.4647 15.1441 12.6632L11.0317 15.4671C10.6998 15.6934 10.25 15.4557 10.25 15.054Z"
                fill="currentColor"
            />
        </svg>
    ),
    Portrait: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width="24"
            height="24"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            strokeWidth="2"
            strokeLinecap="round"
            strokeLinejoin="round"
            className={className}
            {...props}
        >
            <rect width="12" height="20" x="6" y="2" rx="2" />
        </svg>
    ),
    Sparkles: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M12.0312 8.125C8.87219 8.39844 7.14844 10.1222 6.875 13.2812C6.59 10.0731 4.87526 8.48256 1.71875 8.125C4.92515 7.75519 6.50519 6.17515 6.875 2.96875C7.23256 6.12526 8.82306 7.84 12.0312 8.125Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M12.3686 0.786775C12.3582 0.694694 12.2804 0.625094 12.1877 0.625C12.095 0.624906 12.017 0.69435 12.0064 0.786406C11.9374 1.38501 11.7584 1.80594 11.4697 2.09466C11.1809 2.38339 10.76 2.56237 10.1614 2.63141C10.0694 2.64203 9.99988 2.72002 10 2.81269C10.0001 2.90536 10.0697 2.98321 10.1618 2.99363C10.7505 3.06032 11.1804 3.23922 11.4759 3.52946C11.7704 3.81861 11.9531 4.23944 12.0059 4.83384C12.0143 4.92797 12.0932 5.00011 12.1877 5C12.2822 4.99989 12.3609 4.92758 12.3691 4.83343C12.4198 4.24881 12.6023 3.81912 12.8982 3.52319C13.1941 3.22726 13.6238 3.04472 14.2084 2.99411C14.3026 2.98596 14.3749 2.90721 14.375 2.81271C14.3751 2.7182 14.303 2.63929 14.2088 2.63093C13.6144 2.57813 13.1936 2.39541 12.9044 2.10094C12.6142 1.80536 12.4353 1.37549 12.3686 0.786775Z"
                fill="currentColor"
            />
        </svg>
    ),
    Stop: ({ className, ...props }: IconProps) => (
        <svg
            width="24"
            height="24"
            viewBox="0 0 24 24"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path d="M9.5 9.5H14.5V14.5H9.5V9.5Z" fill="currentColor" />
            <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M12 3.5C7.30558 3.5 3.5 7.30558 3.5 12C3.5 16.6944 7.30558 20.5 12 20.5C16.6944 20.5 20.5 16.6944 20.5 12C20.5 7.30558 16.6944 3.5 12 3.5ZM2 12C2 6.47715 6.47715 2 12 2C17.5228 2 22 6.47715 22 12C22 17.5228 17.5228 22 12 22C6.47715 22 2 17.5228 2 12Z"
                fill="currentColor"
            />
        </svg>
    ),
    Styles: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M4.21875 4.375V5.15625C4.21875 5.84661 4.77839 6.40625 5.46875 6.40625H11.4062C12.0966 6.40625 12.6562 5.84661 12.6562 5.15625V3.59375C12.6562 2.90339 12.0966 2.34375 11.4062 2.34375H5.46875C4.77839 2.34375 4.21875 2.90339 4.21875 3.59375V4.375ZM4.21875 4.375H2.96875C2.62357 4.375 2.34375 4.65482 2.34375 5V7.03125C2.34375 7.72162 2.90339 8.28125 3.59375 8.28125H7.5C7.84519 8.28125 8.125 8.56106 8.125 8.90625V9.6875M9.53125 13.2812V11.4062C9.53125 10.6296 8.90162 10 8.125 10C7.34838 10 6.71875 10.6296 6.71875 11.4062V13.2812"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),
    Lightbulb: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M5.46661 11.0938V10.6878C5.46661 10.4515 5.33135 10.2385 5.13002 10.1149C4.99455 10.0316 4.8638 9.9415 4.73826 9.84494C3.66103 9.0165 2.9668 7.71456 2.9668 6.25056C2.9668 3.74771 4.99575 1.71875 7.49858 1.71875C10.0015 1.71875 12.0304 3.74771 12.0304 6.25056C12.0304 7.71456 11.3361 9.0165 10.259 9.84494C10.1334 9.9415 10.0026 10.0316 9.8672 10.1149C9.66583 10.2385 9.53058 10.4515 9.53058 10.6878V11.0938M5.46661 11.0938V11.8743C5.46661 12.9965 6.37639 13.9062 7.49858 13.9062C8.62083 13.9062 9.53058 12.9965 9.53058 11.8743V11.0938M5.46661 11.0938H9.53058"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="square"
                strokeLinejoin="round"
            />
        </svg>
    ),
    LightbulbSlash: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M5.46661 11.0938V10.6878C5.46661 10.4515 5.33135 10.2385 5.13002 10.1149C4.99455 10.0316 4.8638 9.9415 4.73826 9.84494C3.66103 9.0165 2.9668 7.71456 2.9668 6.25056C2.9668 5.43145 3.18411 4.66309 3.56423 4M5.46661 11.0938V11.8743C5.46661 12.9965 6.37639 13.9062 7.49858 13.9062C8.62083 13.9062 9.53058 12.9965 9.53058 11.8743V11.0938M5.46661 11.0938H7.49859H9.53058M9.53058 11.0938V10.6878C9.54789 10.432 9.85184 10.1149 9.85184 10.1149"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="square"
                strokeLinejoin="round"
            />
            <path
                d="M1.71875 1.71875L12.5 12.5"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M11.3816 8.58925C11.7938 7.9065 12.0309 7.10621 12.0309 6.25056C12.0309 3.74771 10.002 1.71875 7.4991 1.71875C6.63093 1.71875 5.58622 1.90585 5.22461 2.2983"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),
    Branch: ({ className, ...props }: IconProps) => (
        <svg
            width="16"
            height="16"
            viewBox="0 0 16 16"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M4.5625 5.65625C5.33915 5.65625 5.96875 5.02665 5.96875 4.25C5.96875 3.47335 5.33915 2.84375 4.5625 2.84375C3.78585 2.84375 3.15625 3.47335 3.15625 4.25C3.15625 5.02665 3.78585 5.65625 4.5625 5.65625Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M4.5625 13.1562C5.33915 13.1562 5.96875 12.5267 5.96875 11.75C5.96875 10.9733 5.33915 10.3438 4.5625 10.3438C3.78585 10.3438 3.15625 10.9733 3.15625 11.75C3.15625 12.5267 3.78585 13.1562 4.5625 13.1562Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M11.4375 5.65625C12.2142 5.65625 12.8438 5.02665 12.8438 4.25C12.8438 3.47335 12.2142 2.84375 11.4375 2.84375C10.6608 2.84375 10.0312 3.47335 10.0312 4.25C10.0312 5.02665 10.6608 5.65625 11.4375 5.65625Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M4.5625 5.65625V10.3438"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M11.4375 5.65625V6.75C11.4375 7.44037 10.8779 8 10.1875 8H5.8125C5.12214 8 4.5625 8.55963 4.5625 9.25V10.3438"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),
    Brand: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M2.96875 2.1875H6.40625V1.25H2.96875V2.1875ZM7.1875 2.96875V10.3125H8.125V2.96875H7.1875ZM2.1875 10.3125V2.96875H1.25V10.3125H2.1875ZM4.6875 12.8125C3.30679 12.8125 2.1875 11.6932 2.1875 10.3125H1.25C1.25 12.211 2.78902 13.75 4.6875 13.75V12.8125ZM7.1875 10.3125C7.1875 11.6932 6.06821 12.8125 4.6875 12.8125V13.75C6.586 13.75 8.125 12.211 8.125 10.3125H7.1875ZM2.96875 1.25C2.01951 1.25 1.25 2.01951 1.25 2.96875H2.1875C2.1875 2.53727 2.53727 2.1875 2.96875 2.1875V1.25ZM7.26175 2.41667L10.2387 4.13543L10.7074 3.32352L7.7305 1.60478L7.26175 2.41667ZM10.5246 5.20263L6.85275 11.5625L7.66469 12.0312L11.3366 5.67138L10.5246 5.20263ZM10.8648 4.76152L12.5836 7.7385L13.3954 7.26975L11.6767 4.29277L10.8648 4.76152ZM12.2976 8.80569L5.93772 12.4776L6.4065 13.2894L12.7664 9.61756L12.2976 8.80569ZM12.5836 7.7385C12.7993 8.11213 12.6713 8.58994 12.2976 8.80569L12.7664 9.61756C13.5884 9.143 13.8701 8.09181 13.3954 7.26975L12.5836 7.7385ZM7.7305 1.60478C7.49619 1.4695 7.242 1.39533 6.98762 1.37818L6.92456 2.31356C7.03919 2.32128 7.15419 2.35457 7.26175 2.41667L7.7305 1.60478ZM6.40625 2.1875C6.53044 2.1875 6.64656 2.21612 6.74963 2.2667L7.16256 1.42504C6.93381 1.3128 6.67669 1.25 6.40625 1.25V2.1875ZM6.74963 2.2667C7.00994 2.39441 7.1875 2.66128 7.1875 2.96875H8.125C8.125 2.29011 7.73163 1.70423 7.16256 1.42504L6.74963 2.2667ZM11.6767 4.29277C11.5415 4.05854 11.3585 3.86727 11.1469 3.72526L10.6245 4.50372C10.7199 4.56771 10.8027 4.65399 10.8648 4.76152L11.6767 4.29277ZM10.2387 4.13543C10.3462 4.19751 10.4325 4.28036 10.4965 4.37571L11.2749 3.85327C11.1329 3.64168 10.9416 3.45874 10.7074 3.32352L10.2387 4.13543ZM10.4965 4.37571C10.6581 4.61645 10.6784 4.93636 10.5246 5.20263L11.3366 5.67138C11.6759 5.08366 11.6281 4.37957 11.2749 3.85327L10.4965 4.37571ZM5.3125 10.3125C5.3125 10.6577 5.03268 10.9375 4.6875 10.9375V11.875C5.55044 11.875 6.25 11.1754 6.25 10.3125H5.3125ZM4.6875 10.9375C4.34232 10.9375 4.0625 10.6577 4.0625 10.3125H3.125C3.125 11.1754 3.82456 11.875 4.6875 11.875V10.9375ZM4.0625 10.3125C4.0625 9.96731 4.34232 9.6875 4.6875 9.6875V8.75C3.82456 8.75 3.125 9.44956 3.125 10.3125H4.0625ZM4.6875 9.6875C5.03268 9.6875 5.3125 9.96731 5.3125 10.3125H6.25C6.25 9.44956 5.55044 8.75 4.6875 8.75V9.6875Z"
                fill="currentColor"
            />
        </svg>
    ),
    Edit: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M7.03125 2.8125C7.29013 2.8125 7.5 2.60263 7.5 2.34375C7.5 2.08487 7.29013 1.875 7.03125 1.875V2.8125ZM13.125 7.96875V7.5H12.1875V7.96875H13.125ZM10.6563 12.1875H4.34375V13.125H10.6563V12.1875ZM2.8125 10.6563V4.34375H1.875V10.6563H2.8125ZM4.34375 2.8125H7.03125V1.875H4.34375V2.8125ZM12.1875 7.96875V10.6563H13.125V7.96875H12.1875ZM4.34375 12.1875C3.98598 12.1875 3.74585 12.1871 3.56093 12.172C3.38147 12.1574 3.29567 12.1312 3.23907 12.1024L2.81346 12.9377C3.02424 13.0451 3.24716 13.087 3.48458 13.1064C3.71654 13.1254 4.00145 13.125 4.34375 13.125V12.1875ZM1.875 10.6563C1.875 10.9986 1.87464 11.2834 1.89359 11.5154C1.91299 11.7529 1.95493 11.9758 2.06233 12.1866L2.89765 11.7609C2.86881 11.7043 2.84264 11.6185 2.82798 11.4391C2.81286 11.2541 2.8125 11.014 2.8125 10.6563H1.875ZM3.23907 12.1024C3.09207 12.0274 2.97255 11.9079 2.89765 11.7609L2.06233 12.1866C2.22711 12.5099 2.49005 12.7729 2.81346 12.9377L3.23907 12.1024ZM10.6563 13.125C10.9986 13.125 11.2834 13.1254 11.5154 13.1064C11.7529 13.087 11.9758 13.0451 12.1866 12.9377L11.7609 12.1024C11.7043 12.1312 11.6185 12.1574 11.4391 12.172C11.2541 12.1871 11.014 12.1875 10.6563 12.1875V13.125ZM12.1875 10.6563C12.1875 11.014 12.1871 11.2541 12.172 11.4391C12.1574 11.6185 12.1312 11.7043 12.1024 11.7609L12.9377 12.1866C13.0451 11.9758 13.087 11.7529 13.1064 11.5154C13.1254 11.2834 13.125 10.9986 13.125 10.6563H12.1875ZM12.1866 12.9377C12.5099 12.7729 12.7729 12.5099 12.9377 12.1866L12.1024 11.7609C12.0274 11.9079 11.9079 12.0274 11.7609 12.1024L12.1866 12.9377ZM2.8125 4.34375C2.8125 3.98598 2.81286 3.74585 2.82798 3.56093C2.84264 3.38147 2.86881 3.29567 2.89765 3.23907L2.06233 2.81346C1.95493 3.02424 1.91299 3.24716 1.89359 3.48458C1.87464 3.71654 1.875 4.00145 1.875 4.34375H2.8125ZM4.34375 1.875C4.00145 1.875 3.71654 1.87464 3.48458 1.89359C3.24716 1.91299 3.02424 1.95493 2.81346 2.06233L3.23907 2.89765C3.29567 2.86881 3.38147 2.84264 3.56093 2.82798C3.74585 2.81286 3.98598 2.8125 4.34375 2.8125V1.875ZM2.89765 3.23907C2.97255 3.09207 3.09207 2.97255 3.23907 2.89765L2.81346 2.06233C2.49005 2.22711 2.22711 2.49005 2.06233 2.81346L2.89765 3.23907Z"
                fill="currentColor"
            />
            <path
                d="M5.46875 9.52908V7.91302C5.46875 7.7472 5.5346 7.58827 5.65181 7.47102L10.9911 2.13174C11.4793 1.64359 12.2707 1.64359 12.7589 2.13174L12.8661 2.23897C13.3543 2.72713 13.3543 3.51859 12.8661 4.00674L7.52681 9.34608C7.40963 9.46327 7.25063 9.52908 7.08488 9.52908H5.46875Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="square"
                strokeLinejoin="round"
            />
        </svg>
    ),
    Build: ({ className, ...props }: IconProps) => (
        <svg
            width="20"
            height="20"
            viewBox="0 0 20 20"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={cn(className)}
            {...props}
        >
            <path
                d="M10 9.9974L12.7458 12.7964C14.2624 14.3421 16.7211 14.3421 18.2376 12.7964C19.7541 11.2506 19.7541 8.74423 18.2376 7.19843C16.7211 5.65261 14.2624 5.65261 12.7458 7.19843L10 9.9974ZM10 9.9974L7.25413 7.19843C5.73763 5.65261 3.27888 5.65261 1.76238 7.19843C0.245875 8.74423 0.245875 11.2506 1.76238 12.7964C3.27888 14.3421 5.73763 14.3421 7.25413 12.7964L10 9.9974Z"
                stroke="currentColor"
                strokeWidth="1.5"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),
    Key: ({ className, ...props }: IconProps) => (
        <svg
            width="21"
            height="22"
            viewBox="0 0 21 22"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M13.5625 12.9688C16.3412 12.9688 18.5938 10.7162 18.5938 7.9375C18.5938 5.15881 16.3412 2.90625 13.5625 2.90625C10.7838 2.90625 8.53125 5.15881 8.53125 7.9375C8.53125 8.35917 8.58312 8.76871 8.68083 9.16012L3.53753 14.3034C3.37344 14.4675 3.28125 14.6901 3.28125 14.9222V17.3438C3.28125 17.827 3.673 18.2188 4.15625 18.2188H6.5779C6.80997 18.2188 7.03252 18.1266 7.19662 17.9625L8.09375 17.0654V14.7188H10.4403L12.34 12.8192C12.7313 12.9169 13.1408 12.9688 13.5625 12.9688Z"
                stroke="currentColor"
                strokeWidth="1.3125"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M15.0938 7.9375C15.0938 8.78319 14.4082 9.46875 13.5625 9.46875C12.7168 9.46875 12.0312 8.78319 12.0312 7.9375C12.0312 7.09181 12.7168 6.40625 13.5625 6.40625C14.4082 6.40625 15.0938 7.09181 15.0938 7.9375Z"
                stroke="currentColor"
                strokeWidth="1.3125"
                strokeLinecap="square"
            />
        </svg>
    ),
    MoveToFolder: ({ className, ...props }: IconProps) => (
        <svg
            width="14"
            height="13"
            viewBox="0 0 14 13"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M6.71875 11.0312H12.0312C12.7216 11.0312 13.2812 10.4716 13.2812 9.78125V4.46875C13.2812 3.77839 12.7216 3.21875 12.0312 3.21875H8.169C7.75106 3.21875 7.36075 3.00987 7.12894 2.66212L6.62106 1.90038C6.38925 1.55263 5.99896 1.34375 5.58102 1.34375H2.96875C2.27839 1.34375 1.71875 1.90339 1.71875 2.59375V6.03125M2.96875 7.90625L4.84375 9.78125M4.84375 9.78125L2.96875 11.6562M4.84375 9.78125H1.09375"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),
    Ask: ({ className, ...props }: IconProps) => (
        <svg
            width="20"
            height="20"
            viewBox="0 0 20 20"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={cn(className)}
            {...props}
        >
            <path
                d="M18.125 10C18.125 5.70312 14.9652 3.125 10 3.125C5.03472 3.125 1.875 5.70312 1.875 10C1.875 11.114 2.64212 13.0046 2.76208 13.2935C2.77285 13.3194 2.78351 13.3431 2.79317 13.3694C2.87574 13.5947 3.21435 14.7939 1.875 16.569C3.68056 17.4283 5.59805 16.0157 5.59805 16.0157C6.92469 16.7164 8.50317 16.875 10 16.875C14.9652 16.875 18.125 14.2968 18.125 10Z"
                stroke="currentColor"
                strokeWidth="1.5"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M6.31429 9.37825C6.62927 9.41042 6.875 9.6765 6.875 10C6.875 10.3452 6.59517 10.625 6.25 10.625C5.90483 10.625 5.625 10.3452 5.625 10C5.625 9.65483 5.90483 9.375 6.25 9.375L6.31429 9.37825ZM10 9.375C10.3452 9.375 10.625 9.65483 10.625 10C10.625 10.3452 10.3452 10.625 10 10.625C9.65483 10.625 9.375 10.3452 9.375 10C9.375 9.65483 9.65483 9.375 10 9.375ZM13.75 9.375C14.0952 9.375 14.375 9.65483 14.375 10C14.375 10.3452 14.0952 10.625 13.75 10.625C13.4048 10.625 13.125 10.3452 13.125 10C13.125 9.65483 13.4048 9.375 13.75 9.375Z"
                fill="currentColor"
                stroke="currentColor"
                strokeWidth="0.5"
                strokeLinecap="round"
            />
        </svg>
    ),
    Library: ({ className, ...props }: IconProps) => (
        <svg
            xmlns="http://www.w3.org/2000/svg"
            width="17"
            height="18"
            viewBox="0 0 17 18"
            fill="none"
            className={className}
            {...props}
        >
            <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M10.3264 2.5957L15.0808 15.0758L13.7569 15.5801L9.00256 3.10003L10.3264 2.5957ZM3.54167 2.62438V15.3744H2.125V2.62438H3.54167ZM7.08333 2.62438V15.3744H5.66667V2.62438H7.08333Z"
                fill="currentColor"
            />
        </svg>
    ),
    Rotate: ({ className, ...props }: { className?: string; [key: string]: any }) => (
        <svg
            width="16"
            height="16"
            viewBox="0 0 15 16"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M12.197 9.65567C12.3003 7.94296 12.0004 6.57856 10.7554 5.33352C8.74176 3.31988 5.477 3.31988 3.46336 5.33352C2.48972 6.30716 1.98685 7.57332 1.95477 8.84912"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M13.8576 8.65058L12.4213 10.0869C12.2382 10.2699 11.9414 10.2699 11.7584 10.0869L10.3221 8.65058"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),

    ArrowDown: ArrowDownIcon,
    ArrowLeft: ArrowLeftIcon,
    ArrowRight: ArrowRightIcon,
    ArrowUp: ArrowUpIcon,
    AlignLeft: AlignLeftIcon,
    AlignCenterHorizontally: AlignCenterHorizontallyIcon,
    AlignRight: AlignRightIcon,
    AlignTop: AlignTopIcon,
    AlignCenterVertically: AlignCenterVerticallyIcon,
    AlignBottom: AlignBottomIcon,

    BorderAll: BorderAllIcon,
    BorderBottom: BorderBottomIcon,
    BorderDashed: BorderDashedIcon,
    BorderDotted: BorderDottedIcon,
    BorderLeft: BorderLeftIcon,
    BorderRight: BorderRightIcon,
    BorderSolid: BorderSolidIcon,
    BorderTop: BorderTopIcon,
    Box: BoxIcon,
    Button: ButtonIcon,
    Bookmark: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M12.0312 12.6572V2.96875C12.0312 2.27839 11.4716 1.71875 10.7812 1.71875H4.21875C3.52839 1.71875 2.96875 2.27839 2.96875 2.96875V12.6572C2.96875 13.1576 3.52759 13.4551 3.94274 13.1756L6.802 11.2511C7.224 10.9671 7.776 10.9671 8.198 11.2511L11.0573 13.1756C11.4724 13.4551 12.0312 13.1576 12.0312 12.6572Z"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),
    BookmarkFilled: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M12.5 12.6572C12.5 13.5328 11.5224 14.0532 10.7959 13.5645L7.93652 11.6396C7.67275 11.4621 7.32725 11.4621 7.06348 11.6396L4.2041 13.5645C3.47767 14.0531 2.50003 13.5329 2.5 12.6572V2.96875C2.5 2.01951 3.26951 1.25 4.21875 1.25H10.7812C11.7305 1.25 12.5 2.01951 12.5 2.96875V12.6572Z"
                fill="currentColor"
            />
        </svg>
    ),
    BoxModel: BoxModelIcon,

    ChatBubble: ChatBubbleIcon,
    Check: CheckIcon,
    CheckCircled: CheckCircledIcon,
    Checkbox: CheckboxIcon,
    ChevronDown: ChevronDownIcon,
    ChevronRight: ChevronRightIcon,
    ChevronUp: ChevronUpIcon,
    CircleBackslash: CircleBackslashIcon,
    Clipboard: ClipboardIcon,
    ClipboardCopy: ClipboardCopyIcon,
    Code: CodeIcon,
    ComponentInstance: ComponentInstanceIcon,
    Copy: CopyIcon,
    CornerTopLeft: CornerTopLeftIcon,
    Corners: CornersIcon,
    CounterClockwiseClock: CounterClockwiseClockIcon,
    CrossL: Cross1Icon,
    CrossS: Cross2Icon,
    CrossCircled: CrossCircledIcon,
    Cube: CubeIcon,
    CursorArrow: CursorArrowIcon,
    Circle: CircleIcon,
    CreditCard: CreditCardIcon,
    Commit: CommitIcon,

    Desktop: DesktopIcon,
    DotsVertical: DotsVerticalIcon,
    DotsHorizontal: DotsHorizontalIcon,
    Download: DownloadIcon,
    DropdownMenu: DropdownMenuIcon,
    DragHandleDots: DragHandleDots2Icon,

    ExclamationTriangle: ExclamationTriangleIcon,
    Exit: ExitIcon,
    ExternalLink: ExternalLinkIcon,
    EyeOpen: EyeOpenIcon,
    EyeClosed: EyeClosedIcon,
    EnvelopeClosed: EnvelopeClosedIcon,

    File: FileIcon,
    Frame: FrameIcon,

    Gear: GearIcon,
    GitHubLogo: GitHubLogoIcon,
    Globe: GlobeIcon,
    Group: GroupIcon,

    Hand: HandIcon,

    Image: ImageIcon,
    Input: InputIcon,
    InfoCircled: InfoCircledIcon,

    Keyboard: KeyboardIcon,

    Laptop: LaptopIcon,
    LayoutMasonry: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M12.1875 4.34375V10.6563H13.125V4.34375H12.1875ZM10.6563 12.1875H4.34375V13.125H10.6563V12.1875ZM2.8125 10.6563V4.34375H1.875V10.6563H2.8125ZM4.34375 2.8125H10.6563V1.875H4.34375V2.8125ZM4.34375 12.1875C3.98598 12.1875 3.74585 12.1871 3.56093 12.172C3.38147 12.1574 3.29567 12.1312 3.23907 12.1024L2.81346 12.9377C3.02424 13.0451 3.24716 13.087 3.48458 13.1064C3.71654 13.1254 4.00145 13.125 4.34375 13.125V12.1875ZM1.875 10.6563C1.875 10.9986 1.87464 11.2834 1.89359 11.5154C1.91299 11.7529 1.95493 11.9758 2.06233 12.1866L2.89765 11.7609C2.86881 11.7043 2.84264 11.6185 2.82798 11.4391C2.81286 11.2541 2.8125 11.014 2.8125 10.6563H1.875ZM3.23907 12.1024C3.09207 12.0274 2.97255 11.9079 2.89765 11.7609L2.06233 12.1866C2.22711 12.5099 2.49005 12.7729 2.81346 12.9377L3.23907 12.1024ZM12.1875 10.6563C12.1875 11.014 12.1871 11.2541 12.172 11.4391C12.1574 11.6185 12.1312 11.7043 12.1024 11.7609L12.9377 12.1866C13.0451 11.9758 13.087 11.7529 13.1064 11.5154C13.1254 11.2834 13.125 10.9986 13.125 10.6563H12.1875ZM10.6563 13.125C10.9986 13.125 11.2834 13.1254 11.5154 13.1064C11.7529 13.087 11.9758 13.0451 12.1866 12.9377L11.7609 12.1024C11.7043 12.1312 11.6185 12.1574 11.4391 12.172C11.2541 12.1871 11.014 12.1875 10.6563 12.1875V13.125ZM12.1024 11.7609C12.0274 11.9079 11.9079 12.0274 11.7609 12.1024L12.1866 12.9377C12.5099 12.7729 12.7729 12.5099 12.9377 12.1866L12.1024 11.7609ZM13.125 4.34375C13.125 4.00145 13.1254 3.71654 13.1064 3.48458C13.087 3.24716 13.0451 3.02424 12.9377 2.81346L12.1024 3.23907C12.1312 3.29567 12.1574 3.38147 12.172 3.56093C12.1871 3.74585 12.1875 3.98598 12.1875 4.34375H13.125ZM10.6563 2.8125C11.014 2.8125 11.2541 2.81286 11.4391 2.82798C11.6185 2.84264 11.7043 2.86881 11.7609 2.89765L12.1866 2.06233C11.9758 1.95493 11.7529 1.91299 11.5154 1.89359C11.2834 1.87464 10.9986 1.875 10.6563 1.875V2.8125ZM12.9377 2.81346C12.7729 2.49005 12.5099 2.22711 12.1866 2.06233L11.7609 2.89765C11.9079 2.97255 12.0274 3.09207 12.1024 3.23907L12.9377 2.81346ZM2.8125 4.34375C2.8125 3.98598 2.81286 3.74585 2.82798 3.56093C2.84264 3.38147 2.86881 3.29567 2.89765 3.23907L2.06233 2.81346C1.95493 3.02424 1.91299 3.24716 1.89359 3.48458C1.87464 3.71654 1.875 4.00145 1.875 4.34375H2.8125ZM4.34375 1.875C4.00145 1.875 3.71654 1.87464 3.48458 1.89359C3.24716 1.91299 3.02424 1.95493 2.81346 2.06233L3.23907 2.89765C3.29567 2.86881 3.38147 2.84264 3.56093 2.82798C3.74585 2.81286 3.98598 2.8125 4.34375 2.8125V1.875ZM2.89765 3.23907C2.97255 3.09207 3.09207 2.97255 3.23907 2.89765L2.81346 2.06233C2.49005 2.22711 2.22711 2.49005 2.06233 2.81346L2.89765 3.23907Z"
                fill="currentColor"
            />
            <path
                d="M7.5 8.4375H7.03125V9.375H7.5V8.4375ZM12.6562 9.375H13.125V8.4375H12.6562V9.375ZM7.5 9.375H12.6562V8.4375H7.5V9.375Z"
                fill="currentColor"
            />
            <path
                d="M7.5 6.5625H7.96875V5.625H7.5V6.5625ZM2.34375 5.625H1.875V6.5625H2.34375V5.625ZM7.5 5.625H2.34375V6.5625H7.5V5.625Z"
                fill="currentColor"
            />
            <path
                d="M7.03125 12.6562V13.125H7.96875V12.6562H7.03125ZM7.96875 2.34375V1.875H7.03125V2.34375H7.96875ZM7.03125 2.34375V12.6562H7.96875V2.34375H7.03125Z"
                fill="currentColor"
            />
        </svg>
    ),
    LayoutWindow: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M12.1875 4.34375V10.6563H13.125V4.34375H12.1875ZM10.6563 12.1875H4.34375V13.125H10.6563V12.1875ZM2.8125 10.6563V4.34375H1.875V10.6563H2.8125ZM4.34375 2.8125H10.6563V1.875H4.34375V2.8125ZM4.34375 12.1875C3.98598 12.1875 3.74585 12.1871 3.56093 12.172C3.38147 12.1574 3.29567 12.1312 3.23907 12.1024L2.81346 12.9377C3.02424 13.0451 3.24716 13.087 3.48458 13.1064C3.71654 13.1254 4.00145 13.125 4.34375 13.125V12.1875ZM1.875 10.6563C1.875 10.9986 1.87464 11.2834 1.89359 11.5154C1.91299 11.7529 1.95493 11.9758 2.06233 12.1866L2.89765 11.7609C2.86881 11.7043 2.84264 11.6185 2.82798 11.4391C2.81286 11.2541 2.8125 11.014 2.8125 10.6563H1.875ZM3.23907 12.1024C3.09207 12.0274 2.97255 11.9079 2.89765 11.7609L2.06233 12.1866C2.22711 12.5099 2.49005 12.7729 2.81346 12.9377L3.23907 12.1024ZM12.1875 10.6563C12.1875 11.014 12.1871 11.2541 12.172 11.4391C12.1574 11.6185 12.1312 11.7043 12.1024 11.7609L12.9377 12.1866C13.0451 11.9758 13.087 11.7529 13.1064 11.5154C13.1254 11.2834 13.125 10.9986 13.125 10.6563H12.1875ZM10.6563 13.125C10.9986 13.125 11.2834 13.1254 11.5154 13.1064C11.7529 13.087 11.9758 13.0451 12.1866 12.9377L11.7609 12.1024C11.7043 12.1312 11.6185 12.1574 11.4391 12.172C11.2541 12.1871 11.014 12.1875 10.6563 12.1875V13.125ZM12.1024 11.7609C12.0274 11.9079 11.9079 12.0274 11.7609 12.1024L12.1866 12.9377C12.5099 12.7729 12.7729 12.5099 12.9377 12.1866L12.1024 11.7609ZM13.125 4.34375C13.125 4.00145 13.1254 3.71654 13.1064 3.48458C13.087 3.24716 13.0451 3.02424 12.9377 2.81346L12.1024 3.23907C12.1312 3.29567 12.1574 3.38147 12.172 3.56093C12.1871 3.74585 12.1875 3.98598 12.1875 4.34375H13.125ZM10.6563 2.8125C11.014 2.8125 11.2541 2.81286 11.4391 2.82798C11.6185 2.84264 11.7043 2.86881 11.7609 2.89765L12.1866 2.06233C11.9758 1.95493 11.7529 1.91299 11.5154 1.89359C11.2834 1.87464 10.9986 1.875 10.6563 1.875V2.8125ZM12.9377 2.81346C12.7729 2.49005 12.5099 2.22711 12.1866 2.06233L11.7609 2.89765C11.9079 2.97255 12.0274 3.09207 12.1024 3.23907L12.9377 2.81346ZM2.8125 4.34375C2.8125 3.98598 2.81286 3.74585 2.82798 3.56093C2.84264 3.38147 2.86881 3.29567 2.89765 3.23907L2.06233 2.81346C1.95493 3.02424 1.91299 3.24716 1.89359 3.48458C1.87464 3.71654 1.875 4.00145 1.875 4.34375H2.8125ZM4.34375 1.875C4.00145 1.875 3.71654 1.87464 3.48458 1.89359C3.24716 1.91299 3.02424 1.95493 2.81346 2.06233L3.23907 2.89765C3.29567 2.86881 3.38147 2.84264 3.56093 2.82798C3.74585 2.81286 3.98598 2.8125 4.34375 2.8125V1.875ZM2.89765 3.23907C2.97255 3.09207 3.09207 2.97255 3.23907 2.89765L2.81346 2.06233C2.49005 2.22711 2.22711 2.49005 2.06233 2.81346L2.89765 3.23907Z"
                fill="currentColor"
            />
            <path
                d="M2.34375 7.5H12.6562"
                stroke="currentColor"
                strokeWidth="0.9375"
                strokeLinecap="square"
            />
            <path
                d="M7.96875 2.34375V1.875H7.03125V2.34375H7.96875ZM7.03125 12.6562V13.125H7.96875V12.6562H7.03125ZM7.03125 2.34375V7.5H7.96875V2.34375H7.03125ZM7.03125 7.5V12.6562H7.96875V7.5H7.03125Z"
                fill="currentColor"
            />
        </svg>
    ),
    Link: Link2Icon,
    LinkNone: LinkNone1Icon,
    ListBullet: ListBulletIcon,
    ListCheck: ListCheckIcon,
    LockOpen: LockOpen1Icon,
    LockClosed: LockClosedIcon,

    MagnifyingGlass: MagnifyingGlassIcon,
    MagicWand: MagicWandIcon,
    Minus: MinusIcon,
    MinusCircled: MinusCircledIcon,
    Mobile: MobileIcon,
    Moon: MoonIcon,
    MixerHorizontal: MixerHorizontalIcon,
    MixerVertical: MixerVerticalIcon,
    MessageSquare: MessageSquareIcon,

    Pencil: Pencil1Icon,
    PencilPaper: Pencil2Icon,
    Pilcrow: PilcrowIcon,
    PinLeft: PinLeftIcon,
    PinRight: PinRightIcon,
    Plus: PlusIcon,
    PlusCircled: PlusCircledIcon,
    Person: PersonIcon,

    QuestionMarkCircled: QuestionMarkCircledIcon,
    Reload: ReloadIcon,
    RestartSandbox: ({ className, ...props }: IconProps) => (
        <svg
            width="15"
            height="15"
            viewBox="0 0 15 15"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M7.15756 7.497V13.354M7.15756 7.497L1.98945 4.59M7.15756 7.497L12.1619 4.68198M8.90971 12.9067L7.83305 13.5123C7.41355 13.7483 6.9013 13.7483 6.4818 13.5123L2.17514 11.0898C1.7412 10.8457 1.47266 10.3866 1.47266 9.88866V5.1053C1.47266 4.60742 1.7412 4.14825 2.17514 3.90416L6.4818 1.48167C6.9013 1.24569 7.41355 1.24569 7.83305 1.48167L12.1397 3.90416C12.5737 4.14825 12.8422 4.60742 12.8422 5.1053V6.30114V6.61615"
                stroke="currentColor"
                strokeWidth="0.9261"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
            <path
                d="M11.4963 7.89844L11.4984 9.99844M9.92344 8.83488C9.59671 9.20478 9.39844 9.69081 9.39844 10.2231C9.39844 11.3818 10.3377 12.321 11.4963 12.321C12.655 12.321 13.5942 11.3818 13.5942 10.2231C13.5942 9.69081 13.396 9.20478 13.0692 8.83488"
                stroke="currentColor"
                strokeWidth="0.84"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),
    Reset: ResetIcon,
    RowSpacing: RowSpacingIcon,

    Scissors: ScissorsIcon,
    Section: SectionIcon,
    Shadow: ShadowIcon,
    Share: Share2Icon,
    Size: SizeIcon,
    Sun: SunIcon,
    SpaceBetweenHorizontally: SpaceBetweenHorizontallyIcon,
    SpaceBetweenVertically: SpaceBetweenVerticallyIcon,
    Square: SquareIcon,
    SquareX: SquareXIcon,
    SquareCheck: SquareCheckIcon,
    SketchLogo: SketchLogoIcon,

    MailX: MailXIcon,

    Text: TextIcon,
    TextAlignCenter: TextAlignCenterIcon,
    TextAlignLeft: TextAlignLeftIcon,
    TextAlignRight: TextAlignRightIcon,
    TextAlignJustified: ({ className, ...props }: IconProps) => (
        <svg
            width="24"
            height="24"
            viewBox="0 0 24 24"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <path
                d="M3.75 4.75H20.25M3.75 12H20.25M3.75 19.25H20.25"
                stroke="currentColor"
                strokeWidth="1.5"
                strokeLinecap="round"
                strokeLinejoin="round"
            />
        </svg>
    ),
    Trash: TrashIcon,
    Tokens: TokensIcon,
    Upload: UploadIcon,

    Video: VideoIcon,
    ViewGrid: ViewGridIcon,
    ViewHorizontal: ViewHorizontalIcon,
    ViewVertical: ViewVerticalIcon,

    EmptyState: ({ className, ...props }: IconProps) => (
        <svg
            width="130"
            height="119"
            viewBox="0 0 130 119"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className={className}
            {...props}
        >
            <g filter="url(#filter0_d_4954_166260)">
                <rect
                    x="14.75"
                    y="10.5"
                    width="90"
                    height="90"
                    fill="url(#paint0_linear)"
                    fillOpacity="0.2"
                    shapeRendering="crispEdges"
                />
                <rect
                    x="15"
                    y="10.75"
                    width="89.5"
                    height="89.5"
                    className="stroke-gray-300 dark:stroke-gray-600"
                    strokeWidth="0.5"
                    strokeDasharray="4 4"
                    shapeRendering="crispEdges"
                />
            </g>
            <g filter="url(#filter1_d_4954_166260)">
                <path
                    d="M112.018 81.4171L117.758 78.8025L111.789 65.6879L122.654 65.2087L98.5703 44.3438V76.1775L106.039 68.3025L112.018 81.4171Z"
                    className="fill-gray-200 stroke-gray-400 dark:fill-gray-900 dark:stroke-gray-500"
                    strokeLinejoin="round"
                />
            </g>
            <defs>
                <linearGradient
                    id="paint0_linear"
                    x1="59.75"
                    y1="10.5"
                    x2="59.75"
                    y2="100.5"
                    gradientUnits="userSpaceOnUse"
                >
                    <stop className="[stop-color:var(--color-gray-50)] dark:[stop-color:var(--color-gray-700)]" />
                    <stop
                        offset="1"
                        className="[stop-color:var(--color-gray-200)] dark:[stop-color:var(--color-gray-900)]"
                    />
                </linearGradient>
                <filter
                    id="filter0_d_4954_166260"
                    x="0.75"
                    y="0.5"
                    width="118"
                    height="118"
                    filterUnits="userSpaceOnUse"
                    colorInterpolationFilters="sRGB"
                >
                    <feFlood floodOpacity="0" result="BackgroundImageFix" />
                    <feColorMatrix
                        in="SourceAlpha"
                        type="matrix"
                        values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 127 0"
                        result="hardAlpha"
                    />
                    <feOffset dy="4" />
                    <feGaussianBlur stdDeviation="7" />
                    <feComposite in2="hardAlpha" operator="out" />
                    <feColorMatrix
                        type="matrix"
                        values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0.25 0"
                    />
                    <feBlend
                        mode="normal"
                        in2="BackgroundImageFix"
                        result="effect1_dropShadow_4954_166260"
                    />
                    <feBlend
                        mode="normal"
                        in="SourceGraphic"
                        in2="effect1_dropShadow_4954_166260"
                        result="shape"
                    />
                </filter>
                <filter
                    id="filter1_d_4954_166260"
                    x="85.25"
                    y="43"
                    width="48"
                    height="48"
                    filterUnits="userSpaceOnUse"
                    colorInterpolationFilters="sRGB"
                >
                    <feFlood floodOpacity="0" result="BackgroundImageFix" />
                    <feColorMatrix
                        in="SourceAlpha"
                        type="matrix"
                        values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 127 0"
                        result="hardAlpha"
                    />
                    <feOffset dy="4" />
                    <feGaussianBlur stdDeviation="2" />
                    <feComposite in2="hardAlpha" operator="out" />
                    <feColorMatrix
                        type="matrix"
                        values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0.25 0"
                    />
                    <feBlend
                        mode="normal"
                        in2="BackgroundImageFix"
                        result="effect1_dropShadow_4954_166260"
                    />
                    <feBlend
                        mode="normal"
                        in="SourceGraphic"
                        in2="effect1_dropShadow_4954_166260"
                        result="shape"
                    />
                </filter>
            </defs>
        </svg>
    ),
    TextColorSymbol: ({ className, ...props }: IconProps) => (
        <svg
            width="14"
            height="14"
            viewBox="0 0 14 14"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            className

... [Content truncated - file is very large] ...
```

## High-Level Overview

This file is located at `packages/ui/src/components/icons/index.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Dependencies/Imports

- `@radix-ui/react-icons`
- `lucide-react`
- `../../utils`
- `./header-level-icons/h1Icon`
- `./header-level-icons/h2Icon`
- `./header-level-icons/h3Icon`
- `./header-level-icons/h4Icon`
- `./header-level-icons/h5Icon`
- `./header-level-icons/h6Icon`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
